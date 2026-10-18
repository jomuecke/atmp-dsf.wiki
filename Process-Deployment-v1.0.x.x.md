# ATMP Process Deployment v1.0.x.x

Deploying the ATMP data transfer process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE). For information of fixed issues and new features see [Release Notes v1.0.1.0](https://github.com/jomuecke/atmp-dsf/releases/tag/v1.0.1.0).

## Prerequisites

- A DSF installation of version 2.1.0 or higher (process API 2.1.0), Java 25 and FHIR R4 / 4.0.1. An installation guide can be found [here](https://dsf.dev).

## Deployment

Add the `atmp-dsf-1.0.1.0.jar` to the DSF BPE folder `/opt/bpe/process`:

```sh
wget https://github.com/jomuecke/atmp-dsf/releases/download/v1.0.1.0/atmp-dsf-1.0.1.0.jar
```

Download `SHA256SUMS` from the same release and verify the JAR before copying it into the BPE:

```sh
wget https://github.com/jomuecke/atmp-dsf/releases/download/v1.0.1.0/SHA256SUMS
sha256sum --check SHA256SUMS
```

Make sure the process is readable by the bpe user or group, for example by executing:

```sh
sudo chmod 440 atmp-dsf-1.0.1.0.jar
sudo chown root:bpe atmp-dsf-1.0.1.0.jar
```

## Register access

- Obtain a dedicated ATMP client certificate, its private key and the HTTPS endpoint's CA bundle from the register
  operator. Use a separate identity from the DSF peer certificate.
- Configure the final HTTPS import URL and the site's BHZ/API key. Redirects are rejected. DSF's outbound proxy
  settings apply; a forward proxy must support HTTPS `CONNECT` without TLS interception.
- Restart the BPE after replacing certificates. Existing transfer instances resume from their persisted state.
- When upgrading from `1.0.0.0` to `1.0.1.0`, provide the required certificate files and remove
  `DE_UKHD_ATMP_API_MTLS_ENABLED`.

The register operator manages the ingress and its connection to the register backend.

## Configuration

The configuration of the ATMP process is described [here](Process-Configuration-v1.0.x.x).

## Preparations & Starting the ATMP Process

How to prepare the local clinical FHIR store and how to start the ATMP process at a DIC is described [here](Process-Preparation-and-Start-v1.0.x.x).

## Building from source

The build requires Maven, Java 25, and read access to the MII GitHub Packages repository declared in `pom.xml`.

```shell
mvn --batch-mode --fail-at-end clean verify
```

The `verify` lifecycle runs the test suite, formatting and import checks, PMD, and SpotBugs. The resulting plugin is
written to `target/atmp-dsf-<version>.jar`.
