# ATMP Process Deployment v1.0.x.x

Deploying the ATMP data transfer process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE). For information of fixed issues and new features see [Release Notes v1.0.1.0](https://github.com/jomuecke/atmp-dsf/releases/tag/v1.0.1.0).

## Prerequisites

- A DSF installation of version 2.1.0 or higher. An installation guide can be found [here](https://dsf.dev).

## Deployment

Add the `atmp-dsf-1.0.1.0.jar` to the DSF BPE folder `/opt/bpe/process`:

```sh
wget https://github.com/jomuecke/atmp-dsf/releases/download/v1.0.1.0/atmp-dsf-1.0.1.0.jar
```

Make sure the process is readable by the bpe user or group, for example by executing:

```sh
sudo chmod 440 atmp-dsf-1.0.1.0.jar
sudo chown root:bpe atmp-dsf-1.0.1.0.jar
```

## Configuration

The configuration of the ATMP process is described [here](Process-Configuration-v1.0.x.x).

## Preparations & Starting the ATMP Process

How to prepare the local clinical FHIR store and how to start the ATMP process at a DIC is described [here](Process-Preparation-and-Start-v1.0.x.x).
