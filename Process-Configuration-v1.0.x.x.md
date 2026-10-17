# ATMP Process Configuration v1.0.x.x

The ATMP process is configured using BPE environment variables.

Add the required variables to the BPE deployment configuration of each participating site.

## Environment Variables

<!-- BEGIN GENERATED: copied from target/ConfigDoc_de.ukhd.process.atmp.spring.config.md (mvn package).
     Do not edit by hand. Change the @ProcessDocumentation annotations in AtmpConfig.java and re-copy. -->

### DE_UKHD_ATMP_API_BHZ
- **Property:** de.ukhd.atmp.api.bhz
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** BHZ identity used with the raw register API key to construct the Base64 MEDIC-API-KEY header; leave empty only when the configured key file already contains the complete encoded header value
- **Example:** `bhz-demo`


### DE_UKHD_ATMP_API_CONNECT_TIMEOUT
- **Property:** de.ukhd.atmp.api.connect.timeout
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** ISO-8601 timeout for establishing the connection to the register API
- **Example:** `PT10S`
- **Default:** `PT10S`


### DE_UKHD_ATMP_API_KEY_FILE
- **Property:** de.ukhd.atmp.api.key.file
- **Required:** Yes
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Location of a docker-secret file containing the raw register API key when a BHZ is configured, or the complete encoded MEDIC-API-KEY header value in legacy mode
- **Recommendation:** Configure a BHZ and store only the raw API key in this file
- **Example:** `/run/secrets/atmp_medic_api_key`


### DE_UKHD_ATMP_API_MTLS_CERTIFICATE_CHAIN_FILE
- **Property:** de.ukhd.atmp.api.mtls.certificate.chain.file
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** PEM file with the ATMP client certificate followed by its intermediate CA certificates; required if mTLS is enabled, must not be set otherwise
- **Example:** `/run/secrets/atmp_register_client_certificate.pem`


### DE_UKHD_ATMP_API_MTLS_ENABLED
- **Property:** de.ukhd.atmp.api.mtls.enabled
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Enables mutual TLS (client certificate) for the register connection in addition to the MEDIC-API-KEY header; requires an https register URL and the mTLS certificate chain, private key and trusted server CA files
- **Recommendation:** Use a dedicated ATMP client certificate per site, not the DSF peer certificate
- **Example:** `true`
- **Default:** `false`


### DE_UKHD_ATMP_API_MTLS_PRIVATE_KEY_FILE
- **Property:** de.ukhd.atmp.api.mtls.private.key.file
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** PEM file with the private key of the ATMP client certificate; required if mTLS is enabled, must not be set otherwise
- **Example:** `/run/secrets/atmp_register_client_certificate_private_key.pem`


### DE_UKHD_ATMP_API_MTLS_PRIVATE_KEY_PASSWORD_FILE
- **Property:** de.ukhd.atmp.api.mtls.private.key.password.file
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Secret file with the password of an encrypted mTLS private key; one terminal line ending is ignored, all other characters are part of the password
- **Example:** `/run/secrets/atmp_register_client_certificate_private_key.pem.password`


### DE_UKHD_ATMP_API_MTLS_TRUSTED_SERVER_CAS_FILE
- **Property:** de.ukhd.atmp.api.mtls.trusted.server.cas.file
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** PEM file with the CA certificates trusted to issue the register server certificate; replaces the JVM default trust for the register connection; required if mTLS is enabled, must not be set otherwise
- **Example:** `/run/secrets/atmp_register_server_ca.pem`


### DE_UKHD_ATMP_API_REQUEST_TIMEOUT
- **Property:** de.ukhd.atmp.api.request.timeout
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** ISO-8601 timeout for a complete register API request/response; without it a hung register would block the cycle indefinitely
- **Example:** `PT60S`
- **Default:** `PT60S`


### DE_UKHD_ATMP_API_URL
- **Property:** de.ukhd.atmp.api.url
- **Required:** Yes
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Complete URL of the MEDIC / integrate-ATMP endpoint that accepts collection Bundles; the process posts to this exact URL without appending a path
- **Example:** `https://medic-staging.dkfz.de/medic-import`


### DE_UKHD_ATMP_FHIR_SERVER_ID
- **Property:** de.ukhd.atmp.fhir.server.id
- **Required:** Yes
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** The id of the local (non DSF) FHIR server holding the ATMP study data, configured in the DSF BPE FHIR client connections config (HAPI or Blaze)
- **Example:** `dic-fhir-store`


### DE_UKHD_ATMP_OBSERVATION_LOINC_CODES
- **Property:** de.ukhd.atmp.observation.loinc.codes
- **Required:** Yes
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Comma-separated list of LOINC codes of the laboratory Observations to transfer
- **Example:** `718-7,26464-8`


### DE_UKHD_ATMP_STUDY_IDENTIFIER_SYSTEM
- **Property:** de.ukhd.atmp.study.identifier.system
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Identifier system of the ATMP ResearchStudy in the local FHIR store, leave empty to match by identifier value only
- **Example:** ``


### DE_UKHD_ATMP_STUDY_IDENTIFIER_VALUE
- **Property:** de.ukhd.atmp.study.identifier.value
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Identifier value of the ATMP ResearchStudy in the local FHIR store
- **Example:** ``
- **Default:** `ATMP`


### DE_UKHD_ATMP_TIMER_INTERVAL
- **Property:** de.ukhd.atmp.timer.interval
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** Default ISO-8601 timer interval used when the start Task has no timer-interval input
- **Example:** `PT1H`
- **Default:** `PT1H`


### DE_UKHD_ATMP_WATERMARK_BUFFER
- **Property:** de.ukhd.atmp.watermark.buffer
- **Required:** No
- **Processes:** ukhdde_atmpDataTransfer
- **Description:** ISO-8601 duration subtracted from the watermark on incremental cycles to absorb BPE/FHIR-store clock skew; harmless overlap is absorbed by the register's upsert-by-id
- **Example:** `PT1M`
- **Default:** `PT1M`

<!-- END GENERATED -->

## Operational Notes

- `DE_UKHD_ATMP_FHIR_SERVER_ID` is not the DSF FHIR endpoint. It must point to the FHIR store that contains the ATMP `ResearchStudy`, `ResearchSubject`, `Patient` and `Observation` resources.
- Only Observations with `status = final` and a code from `DE_UKHD_ATMP_OBSERVATION_LOINC_CODES` are sent. There is no built-in LOINC list; a missing or blank value fails plugin startup.
- `DE_UKHD_ATMP_TIMER_INTERVAL` can be overridden per instance by the `timer-interval` start Task input.
- Do not put the API key into a start Task.
- mTLS: setting any mTLS file while mTLS is disabled is a startup error. Hostname verification stays on.
- mTLS credentials are validated at BPE startup. Unreadable files, a key not matching the certificate, a CA certificate as client leaf, or a certificate without TLS client usage (when extended key usage is present) stop the plugin from starting; DSF then terminates running ATMP instances on that site, so submit a new start Task after fixing the configuration (full first cycle).
- An expired or not-yet-valid client certificate does not stop the plugin: an error is logged at startup and the register rejects it, so every cycle fails without advancing the watermark. A warning is logged when the certificate expires within 30 days.
- After certificate renewal, restart the BPE. The transfer loop resumes from its persisted state and sends what changed during the outage.
- TLS failures and HTTP 401/403 abort the current cycle without advancing the watermark; the next cycle retries. A forward proxy must allow HTTPS `CONNECT` to the register without TLS interception. Disabling mTLS does not restore access to an ingress that requires certificates.
- A register request timeout is treated as an unreachable register: the cycle is aborted and retried on the next interval.

## Task Inputs

The start Task can provide process-instance-specific inputs.

### timer-interval

- CodeSystem: `http://ukhd.de/fhir/CodeSystem/atmp-data-transfer`
- Code: `timer-interval`
- Type: `string`
- Required: No
- Example: `PT15M`

This input overrides `DE_UKHD_ATMP_TIMER_INTERVAL` for the started instance.

## Full re-send

There is no `force-bulk` Task input. Every fresh process instance starts without a watermark and with
an empty seen-subject set, so its first cycle already performs a full un-watermarked send.

To deliberately re-send everything, submit the stop Task, wait until the running instance has ended,
then submit a new start Task. Re-sends are safe because the register upserts by stable
`Observation.id`.
