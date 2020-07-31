caf provide following free function in `caf::openssl` to support SSL which have same signatures with free function in `caf::io`.

```
expected<uint16> publish(T, uint16, const char*, bool)
expected<void> unpublish(T x, uint16)
expected<T> remote_actor<T = actor>(actor_system&, string, uint16)
```

Following free function have no corresponding openssl version. If you want to encrypt, try to avoid using these functions. If you already `publish` actor(s) on one node, you don't need `open`. If you want a `node_id` for remote spawn, you can get it from remote actor handle `actor->node()`.

```
expected<uint16> open(actor_system&, uint16, const char*, bool)
expected<node_id> connect(actor_system&, std::string host, uint16_t port)
```

**Don't mix `caf.io` and `caf.openssl`**, If you need encryption, use the openssl module consistently. Once the connections are established, CAF doesn't know whether a connection is encrypted or not and always discards extra connections to nodes it is already connected to.

## Usage

To use these openssl functions, you should loading openssl and middleman module first.

```
CAF_MAIN(caf::io::middleman, caf::openssl::manager)
```

And include necessary header files `caf/openssl/all.hpp`.

caf use **Mutual authentication**, client and server both need certificate.

You can use following configuration options to use openssl：
```
--openssl.cafile='xxx.ca' // Certification Authority (CA) certificate (PEM-formatted)
--openssl.certificate='xxx.pem' // certificate for you app (PEM-formatted)
--openssl.key='xxx.pem' // private key for you app

[optional]--openssl.passphrase='xxx' // passphrase of your private key
[optional]--openssl.capath='xxx' // path to an OpenSSL-style directory of trusted certificates
```

## Demo
server.cpp

```
#include "caf/all.hpp"
#include "caf/io/all.hpp"
#include "caf/openssl/all.hpp"

using namespace caf;

behavior make_pong_behavior() {
    return {
            [](int val) -> int {
                ++val;
                std::cout << "pong " << val << std::endl;
                return val;
            },
            [](std::string str) {
                std::cout << "receive msg: " << str << std::endl;
            }
    };
}

void caf_main(actor_system &system) {
    auto spong = system.spawn(make_pong_behavior);
    caf::openssl::publish(spong, 50602, "localhost");
    std::cout << "already publish spong" << std::endl;

    std::string dummy;
    std::getline(std::cin, dummy);
}

CAF_MAIN(caf::io::middleman, caf::openssl::manager)
```

client.cpp

```
#include "caf/all.hpp"
#include "caf/io/all.hpp"
#include "caf/openssl/all.hpp"
#include <string>
#include <iostream>

using namespace caf;

void caf_main(actor_system &system) {
    auto result = caf::openssl::remote_actor(system, "localhost", 50602);
    if (!result) {
        std::cout << "connect failed, reason: " << system.render(result.error()) << std::endl;
        return;
    }
    std::cout << "address: " << caf::to_string(result->address()) << std::endl;
    auto spong = std::move(*result);
    caf::anon_send(spong, 1);
    caf::anon_send(spong, "hello");

    std::string dummy;
    std::getline(std::cin, dummy);
}

CAF_MAIN(caf::io::middleman, caf::openssl::manager)
```

run server with:

```
server --openssl.cafile=docker/openssl/ca-noenc.crt --openssl.certificate=docker/openssl/node1.cert.pem --openssl.key=docker/openssl/node1.key.pem
```

run client with:

```
client --openssl.cafile=docker/openssl/ca-noenc.crt --openssl.certificate=docker/openssl/node2.cert.pem --openssl.key=docker/openssl/node1.key.pem
```

You can find certificate and key files in `docker/openssl` dir in source code.

openssl commands to check infos inside certificate:

```
openssl x509 -in ca-noenc.crt -text -noout
```

## Demo Script to Generate Self-signed Certiticate
```
mkdir private
mkdir cert
mkdir csr

openssl genrsa -out private/ca-noenc.key 2048
openssl req -new -key private/ca-noenc.key -out csr/ca-noenc.csr -subj "/C=US/ST=CA/L=Berkeley/O=ThoughtWorks/OU=HPC/CN=ca"
openssl x509 -req -days 3650 -in csr/ca-noenc.csr -signkey private/ca-noenc.key -out cert/ca-noenc.crt

openssl genrsa -out private/node1.key.pem 2048
openssl req -new -key private/node1.key.pem -out csr/node1.csr -subj "/C=US/ST=CA/L=Berkeley/O=ThoughtWorks/OU=HPC/CN=node1"
openssl x509 -req -in csr/node1.csr -CA cert/ca-noenc.crt -CAkey private/ca-noenc.key -out cert/node1.cert.pem -CAcreateserial -days 3650 -sha256

openssl genrsa -out private/node2.key.pem 2048
openssl req -new -key private/node2.key.pem -out csr/node2.csr -subj "/C=US/ST=CA/L=Berkeley/O=ThoughtWorks/OU=HPC/CN=node2"
openssl x509 -req -in csr/node2.csr -CA cert/ca-noenc.crt -CAkey private/ca-noenc.key -out cert/node2.cert.pem -CAcreateserial -days 3650 -sha256

openssl genrsa -out private/node3.key.pem 2048
openssl req -new -key private/node3.key.pem -out csr/node3.csr -subj "/C=US/ST=CA/L=Berkeley/O=ThoughtWorks/OU=HPC/CN=node3"
openssl x509 -req -in csr/node3.csr -CA cert/ca-noenc.crt -CAkey private/ca-noenc.key -out cert/node3.cert.pem -CAcreateserial -days 3650 -sha256
```

## Known Issue
1. Client will hangs indefinitely when using `caf::io::remote` while server use `caf::openssl::publish`. [Github Issue 1119](https://github.com/actor-framework/actor-framework/issues/1119) fix in version: 0.17.6
2. If you mix `caf.io` and `caf.openssl`, actors communication may be encrypt or plain.[Github Issue 1128](https://github.com/actor-framework/actor-framework/issues/1128)

## Reference
The [serial article](https://www.golinuxcloud.com/tutorial-pki-certificates-authority-ocsp/) will help you know about certificate related terminologies and how to generate self-signed certificate.