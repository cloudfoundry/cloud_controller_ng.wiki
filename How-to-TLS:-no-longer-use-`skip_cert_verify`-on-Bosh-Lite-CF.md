Do you want your CF release components to be able to securely communicate with each other over mutual TLS? Here's what you need to do.

You'll need certs generated using a root ca/some root cas of your choosing. These instructions give you some CAs for the components necessary to run apps on DEAs.

#How To Do It

### Generate yourself some certs
Generate certs using these scripts in `cf-release` on the branch `bosh-lite-cert-generation`:
  1. `scripts/generate-uaa-certs`
  1. `scripts/generate-blobstore-certs`

### Add the UAA certs to the cf-release manifest
   
  1. `uaa-certs/server-ca.crt`       => `uaa.ca_cert`
  1. `uaa-certs/server.crt`             => `uaa.sslCertificate`
  1. `uaa-certs/server.key`             => `uaa.sslPrivateKey`

### Add the Blobstore certs to the cf-release manifest
  1. `blobstore-certs/server-ca.crt` => `blobstore.tls.ca_cert`
  1. `blobstore-certs/server.crt` => `blobstore.tls.cert`
  1. `blobstore-certs/server.key` => `blobstore.tls.private_key`

### Disable skipping cert verification in the cf-release manifest
  Add to your manifest: `skip_cert_verify: false`

### Maybe do some other things...
  1. This isn't a complete list of certs, if you want to talk to Diego you are going to need to do some more configuration in addition to this!  You can make more certs if you need them by modifying the scripts you used in the first step.


# Further reading:
https://bosh.io/docs/trusted-certs.html
