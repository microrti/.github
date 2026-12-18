# MicroRTI

MicroRTI is an open-source implementation of HLA 4 (IEEE 1516-2025 series) for distributed simulation.
It includes a Run-Time Infrastructure (RTI) server and federate libraries for Rust and Python.
The server and clients communicate over the standard HLA Federate Protocol.

**Run your existing Java and C++ federates on MicroRTI.** Federates written against the standard
HLA 4 (IEEE 1516-2025) or HLA Evolved (IEEE 1516-2010) APIs can keep their application code. Use the
matching Java or C++ library from Pitch's open-source FedProClient and set the RTI address to MicroRTI.

**Bring your DIS simulators.** [microrti-dis-gateway](https://github.com/microrti/microrti-dis-gateway)
brings simulators that speak DIS (IEEE 1278.1, versions 6 and 7, older ones tolerated) into an HLA 4
federation through the RPR FOM 2.0, both ways, without changing them.

[Website](https://microrti.org/) · [Get started](https://microrti.org/docs/start/) · [Documentation](https://microrti.org/docs/)

## Projects and compatible clients

| Project or client | Source | Downloads and guides |
| --- | --- | --- |
| RTI server, Rust client, and operator CLI | [microrti](https://github.com/microrti/microrti) | [GitHub Releases](https://github.com/microrti/microrti/releases), [crates.io](https://crates.io/crates/microrti) |
| Python client | [microrti-python](https://github.com/microrti/microrti-python) | [PyPI](https://pypi.org/project/microrti/) |
| DIS gateway (DIS 6 and 7, RPR FOM 2.0) | [microrti-dis-gateway](https://github.com/microrti/microrti-dis-gateway) | [GitHub Releases](https://github.com/microrti/microrti-dis-gateway/releases), [crates.io](https://crates.io/crates/microrti-dis-gateway), [guide](https://microrti.org/docs/gateways/dis/) |
| Java federates (HLA 4 and HLA Evolved) | [Pitch FedProClient for Java](https://github.com/Pitch-Technologies/FedProClient/tree/v2.1.1/java) | [HLA 4 setup](https://microrti.org/docs/clients/java/), [HLA Evolved example](https://github.com/Pitch-Technologies/FedProClient/tree/v2.1.1/java/sample_evolved) |
| C++ federates (HLA 4 and HLA Evolved, over TCP) | [Pitch FedProClient for C++](https://github.com/Pitch-Technologies/FedProClient/tree/v2.1.1/cpp) | [HLA 4 setup](https://microrti.org/docs/clients/cpp/), [HLA Evolved example](https://github.com/Pitch-Technologies/FedProClient/tree/v2.1.1/cpp/sample_evolved) |
| Website and documentation | [microrti.org](https://github.com/microrti/microrti.org) | [microrti.org](https://microrti.org/) |

The Java and C++ HLA Evolved chat examples from FedProClient v2.1.1 ran without source changes in the
same MicroRTI 0.5.1 federation and exchanged interactions in both directions over TCP. The project
also runs [HLA 4 interoperability tests for Java and C++](https://github.com/microrti/microrti/actions/workflows/interop.yml).

Try your first federate in [Rust](https://microrti.org/docs/start/first-federate-rust/) or [Python](https://microrti.org/docs/start/first-federate-python/).
