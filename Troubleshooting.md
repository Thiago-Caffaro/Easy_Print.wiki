# Troubleshooting

Use the correlation ID shown in an error and move from the web boundary toward CUPS. Never solve a problem by disabling validation or granting the web container administrative/device access.

## Application cannot reach CUPS

1. Check application readiness and the separate CUPS-connectivity status.
2. Confirm the configured host/port from inside the web network namespace.
3. Verify the CUPS container health and listener policy.
4. Review TLS/encryption expectations and CUPS access rules.
5. Use the correlation ID to inspect bounded process outcome and timeout data.

History should remain readable during this failure.

## No queues appear

- Confirm queues exist and are enabled in CUPS.
- Confirm the web client is querying the intended CUPS server.
- Review sanitized `lpstat` fixtures/output shape and parser warnings.
- Treat Avahi/device discovery as a CUPS-container concern.

## An expected option is missing

- Inspect current queue capabilities/defaults in CUPS.
- Record CUPS version, driver/printer application, and the sanitized capability output.
- Confirm the option has an enumerated safe mapping in Easy Print.
- Do not add a model-name exception. Add a fixture and semantic mapping if the capability is genuinely advertised.

## Upload rejected

- Compare extension, detected MIME, file signature, structure validation, and configured size limit.
- Confirm the file is PDF, PNG, or JPEG for the MVP.
- Use the stable error code; do not log or attach document content.

## Submission result is unknown

An unknown result may mean CUPS accepted the job but the client timed out or Easy Print could not parse the job ID. Search current/recent CUPS jobs using the correlation-time window and safe metadata. Do not automatically resubmit, because that can print duplicates.

## Job remains pending or printer is stopped

- Review normalized and raw bounded CUPS state reasons.
- Check paper, ink, cover, connection, driver/filter, and queue acceptance in CUPS.
- Easy Print reports these conditions but does not administer or re-enable queues in v1.0.

## Temporary storage grows

- Check the age-based cleanup task, permissions, configured lifetime, and clock.
- Confirm every terminal submission path schedules/deletes the upload.
- Do not manually delete broad directories; identify and validate the private temporary root first.

## Diagnostic bundle rules

Include application version, deployment type, CUPS version, queue/driver family, timestamps, correlation IDs, stable error codes, and sanitized logs. Exclude documents, credentials, cookies, public tokens, private IPs unless necessary, and full host filesystem paths.

