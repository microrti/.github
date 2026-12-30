# MicroRTI

MicroRTI is an open-source implementation of HLA 4 (IEEE 1516-2025 series) for distributed simulation:
a Run-Time Infrastructure (RTI) server, and federate clients for Rust, Python, Java and C++. The server and
the clients speak the standard HLA Federate Protocol.

[Website](https://microrti.org/) · [Get started](https://microrti.org/docs/start/) · [Documentation](https://microrti.org/docs/) · [Status and limits](https://microrti.org/docs/evaluate/status-and-limits/)

* **Four languages, one federation.** Federates in Rust, Python, Java and C++ join the same federation, over TCP,
  TLS, WebSocket or secure WebSocket.
* **The standard Java and C++ APIs.** A federate written for HLA 4 keeps its code and changes its library.
* **An RTI inside your process.** In the four languages, tests and simulation campaigns can run without a server.
* **DIS simulators too.** The [DIS gateway](https://microrti.org/docs/gateways/dis/) brings simulators that speak DIS
  (IEEE 1278.1, versions 6 and 7) into a federation through the RPR FOM 2.0, both ways, without changing them.

## Projects

| Project | Source | Downloads | Guide |
| --- | --- | --- | --- |
| RTI server, Rust client and operator CLI | [microrti](https://github.com/microrti/microrti) | [GitHub Releases](https://github.com/microrti/microrti/releases), [crates.io](https://crates.io/crates/microrti) | [Install](https://microrti.org/docs/start/install/) |
| Python client | [microrti-python](https://github.com/microrti/microrti-python) | [PyPI](https://pypi.org/project/microrti/) | [Python](https://microrti.org/docs/clients/python/) |
| Java client | [microrti-java](https://github.com/microrti/microrti-java) | [Maven Central](https://central.sonatype.com/artifact/org.microrti/microrti) | [Java](https://microrti.org/docs/clients/java/) |
| C++ client | [microrti-cpp](https://github.com/microrti/microrti-cpp) | [GitHub Releases](https://github.com/microrti/microrti-cpp/releases) | [C++](https://microrti.org/docs/clients/cpp/) |
| DIS gateway | [microrti-dis-gateway](https://github.com/microrti/microrti-dis-gateway) | [GitHub Releases](https://github.com/microrti/microrti-dis-gateway/releases), [crates.io](https://crates.io/crates/microrti-dis-gateway) | [DIS](https://microrti.org/docs/gateways/dis/) |
| Website and documentation | [microrti.org](https://github.com/microrti/microrti.org) | | |

## Coming from HLA Evolved

Federates written against the HLA Evolved APIs (IEEE 1516-2010) in Java or C++ can join through the open-source
[Pitch FedProClient](https://github.com/Pitch-Technologies/FedProClient), a client that MicroRTI did not write:
see [Coming from HLA Evolved](https://microrti.org/docs/start/from-hla-evolved/). The
[interoperability tests](https://github.com/microrti/microrti/actions/workflows/interop.yml) run its HLA 4 clients
against MicroRTI every week.

Try your first federate in [Rust](https://microrti.org/docs/start/first-federate-rust/) or
[Python](https://microrti.org/docs/start/first-federate-python/).
