KMS encryption and decryption operations allow you to pass an “encryption context”. This is additional data (represented as key-value pairs) that, if supplied during encryption, must also be supplied during decryption.

KMS key grants permit access to KMS keys by AWS IAM users or roles. You can specify operations (e.g. Decrypt) and mandate an encryption context.

These two features combined let us restrict access to secrets by services.

When you write a secret, you could supply an environment string (e.g. production or development) and a service name. Then, you could use these values to create the following encryption context and include it in the encryption operation:

“environment:production,service:service-name”

These are included in the encryption context for the secret, and are thus tied to the secret.You must provide these exact same context variables (environment and service) when decrypting the secret.

You would then create a key grant for the production service user could specify that they can only use the KMS credstash key for decryption if they send the “environment:production,service:service-name” encryption context:

`aws kms create-grant --key-id $KEY_ID --grantee-principal "arn:aws:iam::0000000000:role/service-name" --constraints "EncryptionContextEquals={environment=production,service=service-name}" --operations Decrypt`

This way, the service user/role could only get access to the secrets they are intended to get access to. They couldn’t decrypt the secrets for a different service, or a different environment, because they wouldn’t have access to decrypting with that encryption context.

> text copied from #83