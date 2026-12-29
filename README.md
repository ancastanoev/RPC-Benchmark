# rpcbench (draft)

Distributed Systems project, UVT. REST vs gRPC vs Thrift when the payload is an
encrypted ciphertext. C++.

## Idea
client encrypts -> server computes on the ciphertext -> client decrypts

## Compare
- throughput
- latency
- CPU per call
- message size
- each one: encrypted vs plain

## Decide (TODO)
- [ ] encryption library
- [ ] REST library
- [ ] build system
- [ ] repo layout

## Plan (TODO)
- [ ] shared interface
- [ ] crypto
- [ ] REST server
- [ ] gRPC server
- [ ] Thrift server
- [ ] load generator
- [ ] Docker
- [ ] scenarios + results


