Mathieu's original proposal:

```
spdm-measurements = {
  spdm-measurement-artefacts
}

spdm-measurement-artefacts //= (
  &(extracted-measurements: 3809) => spdm-extracted-measurements
  ? &(signature: 3811) => spdm-signature
)

spdm-measurement-artefacts //= (
  &(raw-measurements: 3810) => spdm-raw-measurements
  ? &(signature: 3811) => spdm-signature
)

spdm-measurement-artefacts //= (
  &(extracted-measurements: 3809) => spdm-extracted-measurements
  &(raw-measurements: 3810) => spdm-raw-measurements
  ? &(signature: 3811) => spdm-signature
)

spdm-extracted-measurements = {
  + block-id => spdm-measurement
}

block-id = 1..239

spdm-raw-measurements = {
  "IL1" => bytes
}
```

Thomas's counter proposal:

```
start = spdm-raw-claims /
        spdm-extracted-claims

; Types
;
; VCA
vca-type = bytes
; GET_MEASUREMENTS₁ ‖ MEASUREMENTS₁ ‖ … ‖ GET_MEASUREMENTSₙ ‖ MEASUREMENTSₙ
measurements-type = bytes
; The "CertChain" portions concatenated in offset order give the Table 39
; structure (4-byte Length, RootHash, then the DER certificates)
; TBD(tho): is the header necessary, or should we strip it and return the
; DERs?
; if so, the sema is "concatenated DER X.509 certificates, root-side first,
; leaf last, without the SPDM Table 39 header"
certificate-chain-type = bytes
; DER-encoded cert (or PEM?)
certificate-type = bytes
; The reassembled MEL bytes without any protocol level framing, in
; the same spirit as the certificate-chain
; (MELspecificationSel and MeasurementSpecificationSel and the hash
; algorithm needed for the replay are in the VCA.)
measurement-extension-log-type = bytes ; / reference-type
; Locally unique device id at the time of evidence collection
device-id-type = text
; reference-type = [ uri, eatmc.digest ]

; Claims-sets
; 
; "raw" SPDM claims
spdm-raw-claims = {
  &(eat_profile: 265) => "tag:ietf.org,2026:eat/da/spdm-raw#1.0.0"
  &(device-id: 0) => device-id-type
  spdm-raw-measurements-group
  &(certificate-chain: 3) => certificate-chain-type
  ? &(measurement-extension-log: 4) => measurement-extension-log-type
}

spdm-raw-measurements-group = (
  &(vca: 1) => vca-type
  &(measurements: 2) => measurements-type
)

; "extracted" SPDM claims
spdm-extracted-claims = {
  &(eat_profile: 265) => "tag:ietf.org,2026:eat/da/spdm-extracted#1.0.0"
  spdm-extracted-measurements-group
  &(certificates: 2) => spdm-extracted-certificates
  ? &(measurement-extension-log: 4) => mel-data
}

mel-data = {
  &(measurement-extension-log: 4) => measurement-extension-log-type
  &(mel-specification-sel: 5) => int
  &(measurement-specification-sel: 5) => int
}

spdm-extracted-measurements-group = (
  &(extracted-measurements: 1) => spdm-extracted-measurements
  ? &(raw-measurements: 2) => { spdm-raw-measurements-group }
)

spdm-extracted-certificates = [
  + certificate-type
]

spdm-extracted-measurements = {
  + block-id => spdm-measurement
}

block-id = 1..239
spdm-measurement = "TODO measurement defined in EAT-DA"
```

