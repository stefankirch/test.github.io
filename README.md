---
title: CP/CPS TLS
subtitle: Version 1.0
author: Deutsche Telekom Security GmbH
date: 2026-12-08
copyright: Copyright 2026 Deutsche Telekom Security GmbH
license: This work is licensed under the Creative Commons Attribution 4.0 International License.
---

# CP/CPS TLS


## 1 Introduction



## 1.1 Overview



Deutsche Telekom Security GmbH (hereinafter referred to as *Telekom Security*) operates several Trust Services for issuing certificates. Telekom Security acts as a (qualified) Trust Service Provider ((q)TSP) on the one hand, and Telekom Security operates the qualified trust services of Deutsche Telekom AG on the other.


In addition, Telekom Security has issued a public Sub-CA certificate to the *Verein zur Förderung eines Deutschen Forschungsnetzes e. V. (DFN)*, with which the DFN in turn has issued certificates for its affiliated institutions as an independent TSP. However, this Sub-CA is now in passive operation, i.e. it no longer issues new certificates. There are also currently no plans to issue further Sub-CA certificates to the DFN or other third parties, so this document does not address any more requirements in this regard.


This document is the *CP/CPS TLS* of Telekom Security. In the structure of the [RFC3647], it describes the implementation of all relevant requirements of Regulation (EU) No. 910/2014 of the European Parliament and of the Council ([eIDAS]), the Trust Services Act ([VDG]), the Trust Services Regulation ([VDV]) as well as the following specification and policies of the European Telecommunication Standards Institute ([ETSI]), the CA/Browser Forum ([CABF]) and the relevant Root Stores:  
- [ETSI EN 319 401],
- [ETSI EN 319 411-1],
- [ETSI EN 319 411-2],
- [ETSI EN 319 412-1],
- [ETSI EN 319 412-4],
- [ETSI EN 319 412-5],
- CABF Baseline Requirements for the Issuance and Management of Publicly‐Trusted TLS Server Certificates ([BR])
- CABF Network and Certificate System Security Requirements ([NCSSR]),
- Apple Root Certificate Program ([ACAP]),
- Mozilla Root Store Policy ([MRSP]),
- Microsoft Trusted Root Program - Program Requirements ([MSTRP]),
- Google Chrome Root Program Policy ([GCRPP]),
- CCADB Policy ([CCADB]).

Telekom Security confirms compliance with all relevant requirements of the current version of the above-mentioned documents. In the event of a conflict between this document and the above documents, the provisions of the above documents shall prevail in the following order: 
- Legal regulations from [eIDAS], [VDG] and [VDV] take precedence over the requirements of the root stores.
- Specifications of the root stores [GCRPP], [MRSP], [MSTRP], [ACAP] and [CCADB] take precedence over the requirements of the [CABF].
- Requirements of the [CABF] take precedence over the requirements of [ETSI].
- Requirements from [ETSI] take precedence over the provisions of this document.

This document covers all chapters of the outline listed in [RFC3647#6], non-applicable subchapters are marked *Not applicable*.

The scope of this CP/CPS includes the TLS certificates issued by Trust Services *Server.ID* and *Business.ID OV* in accordance with the DVCP, OVCP or QNCP-w policies. No certificates will be issued in accordance with the IVCP, EVCP or QEVCP-w policies.

The following semantics apply to the requirements listed in this document: 
- Descriptions without special marking apply to all certificates.
- Descriptions marked with **DV** at the beginning only apply to Domain-validated certificates.
- Descriptions marked with **OV** at the beginning only apply to Organization-validated certificates.
- Descriptions marked with **QWAC** at the beginning only apply to qualified certificates according to the QNCP-w (Qualified Web Authentication Certificates) policy.




## 1.2 Document Name and Identification



This document is titled *Telekom Security CP/CPS TLS* and is identified by the OID `1.3.6.1.4.1.7879.13.48`.  
The OID is composed as follows: `{iso (1) identified-organization (3) dod (6) internet (1) private (4) enterprise (1) T-Telesec (7879) PolicyIdendifier (13) Telekom Security CP/CPS TLS (48)}`.




## 1.3 PKI Participants



## 1.3.1 Certification Authorities



The relevant Root and Sub-CA certificates in the scope of this CP/CPS are listed in [TLS-CAs].


Telekom Security does not operate any technically constrained Sub-CAs.


Note: In this document, the term *CA* is used as a synonym for *Root-* and *Sub-CA*. This means that the provisions for *CAs* refer to both *Root-* and *Sub-CAs*, unless otherwise stated. The same applies to the term *CA certificates*, which also includes cross-certificates, if applicable.




## 1.3.2 Registration Authorities



The Registration Authorities (RAs) used are exclusively internal RAs of Telekom Security, i.e. both the validation of the applicant's possession or control over the domain and the validation of the organization is carried out exclusively by Telekom Security.




## 1.3.3 Subscribers



Note: Due to the sometimes different use of the terms in the referenced documents, the terms as they are used in this document are described below.


Subscribers within the meaning of this CP/CPS are organizations for which a certificate is issued and which are legally bound by acceptance of the Terms of Use.


Organisations within the scope of this CP/CPS may be:
- Private organizations, e.g.
  - Limited liability companies
  - Stock corporations
  - Registered associations
  - Registered cooperatives
  - Foundations with legal capacity under private law
- Government Entities, e.g.
  - Federal, state and local governments
  - Universities
  - Chambers of Commerce and Industry
  - Corporations, institutions and foundations under public law
- Other Business Entities that do not belong to the types of organisations mentioned above, e.g., partnerships with legal capacity such as:
  - Civil law partnership
  - General partnership
  - Limited partnership
  - Partnership company
- Mixed forms of the above types


Subjects of the certificates within the meaning of this CP/CPS are devices operated by or on behalf of an organization.


Applicants within the meaning of this CP/CPS are authorised representatives or systems of the applicant organisation who submit the applications to the Trust Service.




## 1.3.4 Relying Parties



Certificate users are people, systems or IT processes that trust the certificates (*relying parties*).




## 1.3.5 Other Participants


No stipulation.



## 1.4 Certificate Usage



## 1.4.1 Appropriate Certificate Uses



The certificates may only be used for TLS server authentication. Only `id-kp-serverAuth` is set as `extendedKeyUsage` in the certificates.




## 1.4.2 Prohibited Certificate Uses



The certificates may not be used for purposes other than those listed in [Section 1.4.1](#141-appropriate-certificate-uses).


Due to the revocation periods that must be strictly adhered to, certificates may only be used in critical environments if it is ensured that the certificates will be replaced in a timely manner within the revocation period!




## 1.5 Policy Administration



## 1.5.1 Organization Administering the Document



This document ist administered by:  
Deutsche Telekom Security GmbH  
Trust Center & ID-Security  
Koblenzer Str. 87-93  
57072 Siegen, Germany




## 1.5.2 Contact Person



The contact for this document is the PKI Compliance Management of the Trust Center, which can be reached by e-mail at <trustcenter-roots@telekom.de>.


To report or suspect a key compromise, misuse or other type of fraud or inappropriate behavior, the contact form *[Certificate Misuse Report]* is available 7x24 hours. Reports received there are immediately forwarded to the appropriate contact persons in PKI Compliance Management.  

When reporting a key compromise, the requirements of [Section 4.9.12](#4912-special-requirements-related-to-key-compromise) must be taken into account.




## 1.5.3 Person Determining CPS Suitability for the Policy



The PKI Compliance Management of the Trust Center is responsible for determining the conformity of this CP/CPS to the policy of the Telekom Security Trust Center, see [Section 1.5.2](#152-contact-person) for contacts.




## 1.5.4 CPS Approval Procedures



New versions of this CP/CPS must be approved by the Trust Center management after the determination of conformity in accordance with [Section 1.5.3](#153-person-determining-cps-suitability-for-the-policy).




## 1.6 Definitions and Acronyms



Definitions and abbreviations are listed in the Annexes to this document:
- Appendix A: [Abbreviations]
- Appendix B: [Definitions]




## 2 Publication and Repository Responsibilities



## 2.1 Repositories



Telekom Security operates a repository of information and documents in accordance with [Section 2.2](#22-publication-of-certification-information) as well as certificate status services in accordance with [Section 4.9](#49-certificate-revocation-and-suspension) and [Section 4.10](#410-certificate-status-services).




## 2.2 Publication of Certification Information



Telekom Security publishes 
- the current version and history of this CP/CPS and the Terms of Use/PKI Disclosure Statements (PDS),
- all CA certificates within the scope of this CP/CPS (see [TLS-CAs]),
- the links to audit certificates and
- the links to the test websites
in the repository in [github]).

Telekom Security also publishes 
- ETSI certificates and, if applicable, eIDAS certificates, and
- the links to current versions of CP/CPS, Terms of Use/PDS and Terms and Conditions
in the [PKI-Repository] on the Trust Center web pages.

Notes: 
- The publication in the repository in github takes place since the restructuring of the CP/CPS of the Telekom Security Trust Center, i.e. with the publication of version 1.0 of this document. All relevant previous versions according to the old structure will continue to be stored in the [PKI-Repository] of the Trust Center.
- Both repositories are publicly and internationally freely available 7x24 hours for read access and are designed to avoid failures as much as possible.
- All versions of this CP/CPS and its predecessors as well as the Terms of Use/PDS are provided with clear validity dates, so that they can be easily assigned to the issued certificates.
- The Terms of Use (relevant for the subscribers) and the PDS (relevant for the certificate users) are summarized in one document, the structure of the document is based on Annex A of [ETSI EN 319 411-1].
- The documents are published in English only.
- The links to the audit attestations and test websites are listed in [TLS-CAs].


TLS certificates are logged according to the requirements of the Root Stores in CT log servers according to [Section 4.3.1.2](#4312-subscriber-certificate-issuance), no further publication takes place.


Telekom Security provides test websites with a valid, a revoked and an expired certificate for each supported certificate type according to [BR] (Domain-validated and Organization-validated) for each TLS root.


New versions of this CP/CPS, new audit attestations and any other new information on CA certificates will be published in the CCADB within seven days in accordance with the CCADB Policy (see [CCADB]).




## 2.3 Time or Frequency of Publication



New versions of this CP/CPS and the Terms of Use/PDS will be published after approval in accordance with [Section 1.5.4](#154-cps-approval-procedures) and before the effective date.


New CA certificates are published in the repository on [github] before they are put into operation.


New sub-CA certificates are published in the CCADB before they are put into operation, but no later than seven days after they are issued.




## 2.4 Access Controls on Repositories



All directories are 
- 7x24 hours for read access publicly and internationally freely available,
- designed to avoid failures as much as possible,
- protected against unauthorized manipulation and data loss.




## 3 Identification and Authentication



## 3.1 Naming



## 3.1.1 Types of Names



In all certificates, the names of the subject are included in the attributes of the `subjectDN` according to [X500] in the form of a distinguished name, see [Section 7.1.4](#714-name-forms).


In subscriber certificates, the *Domain Names* are also included as 'dNSName' in the extension 'subjectAlternativeName', see [Section 7.1.2](#712-certificate-extensions).




## 3.1.2 Need for Names to be Meaningful



The `commonNames` in Sub-CA certificates contain "Telekom Security" or "Deutsche Telekom" as the common abbreviation of the name of the TSP as well as other characteristics such as certificate type, year of issuance and, if applicable, name distinguisher in the case of several identical CAs in the same year of issuance.




## 3.1.3 Anonymity or Pseudonymity of Subscribers



No certificates are issued for onion domain names.




## 3.1.4 Rules for Interpreting Various Name Forms


No stipulation.



## 3.1.5 Uniqueness of Names



The `subjectDNs` of all certificates issued by a CA are unique and each assigned to a subscriber, optionally several certificates with the same `subjectDN` are issued for the same subscriber.


This does not apply to the `subjectDN` in domain-validated certificates. In this case, a `subjectDN` may also be assigned to another subscriber if the latter has proven his rightful ownership of the domain.




## 3.1.6 Recognition, Authentication, and Role of Trademarks



DBA/tradenames are not included in the certificates.




## 3.2 Initial Identity Validation



For the initial validation of the identity of a natural person or an organization, only direct evidence or attestations from appropriate and authorized sources are used.


Evidence is accepted in paper or electronic form.


Only the evidence necessary to verify the identity is requested.




## 3.2.1 Method to Prove Possession of Private Key



To prove posession of the private key, the public key and the associated `commonName` must be handed over in the form of a signed PKCS#10 request.




## 3.2.2 Authentication of Organization Identity


No stipulation.



## 3.2.3 Authentication of Individual Identity


No stipulation.



## 3.2.4 Non-Verified Subscriber Information


No stipulation.



## 3.2.5 Validation of Authority


No stipulation.



## 3.2.6 Criteria for Interoperation


No stipulation.



## 3.2.7 Validation of Control over a Domain or IP Address


No stipulation.



## 3.2.8 Validation of Control over an Email Address


No stipulation.



## 3.3 Identification and Authentication for Re-Key Requests



## 3.3.1 Identification and Authentication for Routine Re-Key


No stipulation.



## 3.3.2 Identification and Authentication for Re-Key After Revocation


No stipulation.



## 3.4 Identification and Authentication for Revocation Request


No stipulation.



## 4 Certificate Life-Cycle Operational Requirements



## 4.1 Certificate Application



## 4.1.1 Who Can Submit a Certificate Application?


No stipulation.



## 4.1.2 Enrollment Process and Responsibilities


No stipulation.



## 4.2 Certificate Application Processing



## 4.2.1 Performing Identification and Authentication Functions


No stipulation.



## 4.2.2 Approval or Rejection of Certificate Applications


No stipulation.



## 4.2.3 Time to Process Certificate Applications


No stipulation.



## 4.3 Certificate Issuance



## 4.3.1 CA Actions During Certificate Issuance



## 4.3.1.1 CA Certificate Issuance


No stipulation.



## 4.3.1.2 Subscriber Certificate Issuance


No stipulation.



## 4.3.2 Notification to Subscriber by the CA of Issuance of Certificate


No stipulation.



## 4.4 Certificate Acceptance



## 4.4.1 Conduct Constituting Certificate Acceptance


No stipulation.



## 4.4.2 Publication of the Certificate by the CA


No stipulation.



## 4.4.3 Notification of Certificate Issuance by the CA to Other Entities


No stipulation.



## 4.5 Key Pair and Certificate Usage



## 4.5.1 Private Key and Certificate Usage


No stipulation.



## 4.5.2 Relying Party Public Key and Certificate Usage


No stipulation.



## 4.6 Certificate Renewal



## 4.6.1 Circumstance for Certificate Renewal


No stipulation.



## 4.6.2 Who May Request Renewal


No stipulation.



## 4.6.3 Processing Certificate Renewal Requests


No stipulation.



## 4.6.4 Notification of New Certificate Issuance to Subscriber


No stipulation.



## 4.6.5 Conduct Constituting Acceptance of a Renewal Certificate


No stipulation.



## 4.6.6 Publication of the Renewal Certificate by the CA


No stipulation.



## 4.6.7 Notification of Certificate Issuance by the CA to Other Entities


No stipulation.



## 4.7 Certificate Re-Key



## 4.7.1 Circumstance for Certificate Re-Key


No stipulation.



## 4.7.2 Who May Request Certification of a New Public Key


No stipulation.



## 4.7.3 Processing Certificate Re-Keying Requests


No stipulation.



## 4.7.4 Notification of New Certificate Issuance to Subscriber


No stipulation.



## 4.7.5 Conduct Constituting Acceptance of a Re-Keyed Certificate


No stipulation.



## 4.7.6 Publication of the Re-Keyed Certificate by the CA


No stipulation.



## 4.7.7 Notification of Certificate Issuance by the CA to Other Entities


No stipulation.



## 4.8 Certificate Modification



## 4.8.1 Circumstance for Certificate Modification


No stipulation.



## 4.8.2 Who May Request Certificate Modification


No stipulation.



## 4.8.3 Processing Certificate Modification Requests


No stipulation.



## 4.8.4 Notification of New Certificate Issuance to Subscriber


No stipulation.



## 4.8.5 Conduct Constituting Acceptance of Modified Certificate


No stipulation.



## 4.8.6 Publication of the Modified Certificate by the CA


No stipulation.



## 4.8.7 Notification of Certificate Issuance by the CA to Other Entities


No stipulation.



## 4.9 Certificate Revocation and Suspension



## 4.9.1 Circumstances for Revocation



## 4.9.1.1 Reasons for Revoking a Sub CA Certificate


No stipulation.



## 4.9.1.2 Reasons for Revoking a Subscriber Certificate


No stipulation.



## 4.9.2 Who Can Request Revocation


No stipulation.



## 4.9.3 Procedure for Revocation Request


No stipulation.



## 4.9.4 Revocation Request Grace Period


No stipulation.



## 4.9.5 Time Within Which CA Must Process the Revocation Request


No stipulation.



## 4.9.6 Revocation Checking Requirement for Relying Parties


No stipulation.



## 4.9.7 CRL Issuance Frequency


No stipulation.



## 4.9.8 Maximum Latency for CRLs


No stipulation.



## 4.9.9 On-line Revocation/Status Checking Availability


No stipulation.



## 4.9.10 On-line Revocation Checking Requirements


No stipulation.



## 4.9.11 Other Forms of Revocation Advertisements Available


No stipulation.



## 4.9.12 Special Requirements Related to Key Compromise


No stipulation.



## 4.9.13 Circumstances for Suspension


No stipulation.



## 4.9.14 Who Can Request Suspension


No stipulation.



## 4.9.15 Procedure for Suspension Request


No stipulation.



## 4.9.16 Limits on Suspension Period


No stipulation.



## 4.10 Certificate Status Services



## 4.10.1 Operational Characteristics



## 4.10.1.1 Operational Characteristics for the Provision of the OCSP Responder


No stipulation.



## 4.10.1.2 Operational Characteristics for the Provision of Revocation Lists


No stipulation.



## 4.10.2 Service Availability


No stipulation.



## 4.10.3 Optional Features


No stipulation.



## 4.11 End of Subscription


No stipulation.



## 4.12 Key Escrow and Recovery



## 4.12.1 Key Escrow and Recovery Policy and Practices


No stipulation.



## 4.12.2 Session Key Encapsulation and Recovery Policy and Practices


No stipulation.



## 5 Facility, Management, and Operational Controls



## 5.1 Physical Controls



## 5.1.1 Site Location and Construction


No stipulation.



## 5.1.2 Physical Access


No stipulation.



## 5.1.3 Power and Air Conditioning


No stipulation.



## 5.1.4 Water Exposures


No stipulation.



## 5.1.5 Fire Prevention and Protection


No stipulation.



## 5.1.6 Media Storage


No stipulation.



## 5.1.7 Waste Disposal


No stipulation.



## 5.1.8 Off-Site Backup


No stipulation.



## 5.2 Procedural Controls



## 5.2.1 Trusted Roles


No stipulation.



## 5.2.2 Number of Persons Required per Task


No stipulation.



## 5.2.3 Identification and Authentication for Each Role


No stipulation.



## 5.2.4 Roles Requiring Separation of Duties


No stipulation.



## 5.3 Personnel Controls



## 5.3.1 Qualifications, Experience, and Clearance Requirements


No stipulation.



## 5.3.2 Background Check Procedures


No stipulation.



## 5.3.3 Training Requirements


No stipulation.



## 5.3.4 Retraining Frequency and Requirements


No stipulation.



## 5.3.5 Job Rotation Frequency and Sequence


No stipulation.



## 5.3.6 Sanctions for Unauthorized Actions


No stipulation.



## 5.3.7 Independent Contractor Requirements


No stipulation.



## 5.3.8 Documentation Supplied to Personnel


No stipulation.



## 5.4 Audit Logging Procedures



## 5.4.1 Types of Events Recorded


No stipulation.



## 5.4.2 Frequency of Processing Log


No stipulation.



## 5.4.3 Retention Period for Audit Log


No stipulation.



## 5.4.4 Protection of Audit Log


No stipulation.



## 5.4.5 Audit Log Backup Procedures


No stipulation.



## 5.4.6 Audit Collection System (Internal vs. External)


No stipulation.



## 5.4.7 Notification to Event-Causing Subject


No stipulation.



## 5.4.8 Vulnerability Assessments


No stipulation.



## 5.5 Records Archival



## 5.5.1 Types of Records Archived


No stipulation.



## 5.5.2 Retention Period for Archive


No stipulation.



## 5.5.3 Protection of Archive


No stipulation.



## 5.5.4 Archive Backup Procedures


No stipulation.



## 5.5.5 Requirements for Timestamping of Records


No stipulation.



## 5.5.6 Archive Collection System (Internal or External)


No stipulation.



## 5.5.7 Procedures to Obtain and Verify Archive Information


No stipulation.



## 5.6 Key Changeover


No stipulation.



## 5.7 Compromise and Disaster Recovery



## 5.7.1 Incident and Compromise Handling Procedures


No stipulation.



## 5.7.2 Computing Resources, Software, and/or Data Are Corrupted


No stipulation.



## 5.7.3 Entity Private Key Compromise Procedures


No stipulation.



## 5.7.4 Business Continuity Capabilities after a Disaster


No stipulation.



## 5.8 CA or RA Termination


No stipulation.



## 6 Technical Security Controls



## 6.1 Key Pair Generation and Installation



## 6.1.1 Key Pair Generation



## 6.1.1.1 CA Key Pair Generation


No stipulation.



## 6.1.1.2 OCSP Signer Key Pair Generation


No stipulation.



## 6.1.1.3 RA Key Pair Generation


No stipulation.



## 6.1.1.4 Subscriber Key Pair Generation


No stipulation.



## 6.1.2 Private Key Delivery to Subscriber


No stipulation.



## 6.1.3 Public Key Delivery to Certificate Issuer


No stipulation.



## 6.1.4 CA Public Key Delivery to Relying Parties


No stipulation.



## 6.1.5 Key Sizes


No stipulation.



## 6.1.6 Public Key Parameters Generation and Quality Checking


No stipulation.



## 6.1.7 Key Usage Purposes


No stipulation.



## 6.2 Private Key Protection and Cryptographic Module Engineering Controls



## 6.2.1 Cryptographic Module Standards and Controls


No stipulation.



## 6.2.2 Private Key (n out of m) Multi-Person Control


No stipulation.



## 6.2.3 Private Key Escrow


No stipulation.



## 6.2.4 Private Key Backup


No stipulation.



## 6.2.5 Private Key Archival


No stipulation.



## 6.2.6 Private Key Transfer into or from a Cryptographic Module


No stipulation.



## 6.2.7 Private Key Storage on Cryptographic Module


No stipulation.



## 6.2.8 Method of Activating Private Key


No stipulation.



## 6.2.9 Method of Deactivating Private Key


No stipulation.



## 6.2.10 Method of Destroying Private Key


No stipulation.



## 6.2.11 Cryptographic Module Rating


No stipulation.



## 6.3 Other Aspects of Key Pair Management



## 6.3.1 Public Key Archival


No stipulation.



## 6.3.2 Certificate Operational Periods and Key Pair Usage Periods


No stipulation.



## 6.4 Activation Data



## 6.4.1 Activation Data Generation and Installation


No stipulation.



## 6.4.2 Activation Data Protection


No stipulation.



## 6.4.3 Other Aspects of Activation Data


No stipulation.



## 6.5 Computer Security Controls



## 6.5.1 Specific Computer Security Technical Requirements


No stipulation.



## 6.5.2 Computer Security Rating


No stipulation.



## 6.6 Life Cycle Technical Controls



## 6.6.1 System Development Controls


No stipulation.



## 6.6.2 Security Management Controls


No stipulation.



## 6.6.3 Life Cycle Security Controls


No stipulation.



## 6.7 Network Security Controls


No stipulation.



## 6.8 Timestamping


No stipulation.



## 7 Certificate, CRL, and OCSP Profiles



## 7.1 Certificate Profiles



The certificate profiles apply to all certificates issued from the date of validity of this CP/CPS. Certificates that have already been issued with profiles according to older versions remain valid, unless their invalidity is explicitly stated.


All certificates are issued in compliance with [RFC5280] and [X509].


This does not apply to *pre-certificates* according to [RFC6962] which are not considered valid certificates within the meaning of [RFC5280].


The serial numbers of the certificates are generated with a cryptographically secure random number generator with an entropy of 126 bits and are unique per issuer.




## 7.1.1 Version Number



All certificates are issued according to version 3 of [X509].




## 7.1.2 Certificate Extensions



For the extensions listed in the tables, the following applies regarding criticality: 
- `keyUsage`, `basicConstraints`  and `precertificate poison extension` will be marked as critical, 
- all other extensions will not be marked as critical.


The following extensions are set for Root CA certificates: 

| **Extension**            | **Description** |
| :---                     | :---            |
| `authorityKeyIdentifier` | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `basicConstraints`       | `cA`= true, `pathLenConstraint` not set |
| `keyUsage`               | `keyCertSign` and `cRLSign`|
| `subjectKeyIdentifier`   | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |


The following extensions are set for Cross CA certificates: 

| **Extension**            | **Description** |
| :---                     | :---            |
| `authorityKeyIdentifier` | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1, corresponds to the `subjectKeyIdentifier` of the cross-signing Root CA |
| `basicConstraints`       | `cA`= true, `pathLenConstraint` not set |
| `keyUsage`               | `keyCertSign` and `cRLSign`|
| `subjectKeyIdentifier`   | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1, corresponds to the `subjectKeyIdentifier` of the cross-signed Root CA |
| `extendedKeyUsage`       | `id-kp-serverAuth` |
| `cRLDistributionPoints`  | HTTP URI of the CRL of the issuing Root CA |
| `authorityInfoAccess`    | `id-ad-caIssuers` with the HTTP URI to retrieve the issuing Root CA certificate, , `id-ad-ocsp` with the HTTP URI of the OCSP Responder of theRoot CA |
| `certificatePolicies`    | according to [Section 7.1.6](#716-certificatepolicies-object-identifier) |


The following extensions are set for Sub CA certificates: 

| **Extension**            | **Description** |
| :---                     | :---            |
| `authorityKeyIdentifier` | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `basicConstraints`       | `cA`= true, `pathLenConstraint`=0 |
| `keyUsage`               | `keyCertSign` and `cRLSign`|
| `subjectKeyIdentifier`   | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `extendedKeyUsage`       | `id-kp-serverAuth` |
| `cRLDistributionPoints`  | HTTP URI of the CRL of the issuing Root CA |
| `authorityInfoAccess`    | `id-ad-caIssuers` with the HTTP URI to retrieve the issuing Root CA certificate, , `id-ad-ocsp` with the HTTP URI of the OCSP Responder of theRoot CA |
| `certificatePolicies`    | according to [Section 7.1.6](#716-certificatepolicies-object-identifier) |


The following extensions are set for OCSP Signer certificates: 

| **Extension**            | **Description** |
| :---                     | :---            |
| `authorityKeyIdentifier` | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `keyUsage`               | `digitalSignature` |
| `subjectKeyIdentifier`   | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `extendedKeyUsage`       | `id-kp-OCSPSigning` |
| `id-pkix-ocsp-nocheck`   | `NULL` |


The following extensions are set for TLS certificates: 

| **Extension**                     | **Description** |
| :---                              | :---            |
| `authorityKeyIdentifier`          | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `basicConstraints`                | `cA`= false, `pathLenConstraint` not set |
| `keyUsage`                        | `digitalSignature`, optional additionally `keyEncipherment` oder `keyAgreement`|
| `subjectKeyIdentifier`            | `keyIdentifier` according to [RFC5280] chap. 4.2.1.1 |
| `subjectAltName`                  | one or more FQDNs or Wildcard Domain Names as `dNSName` (only *P-Label* or *NR-LDH Label*, *in‐addr.arpa* und *ip6.arpa* are not set) | 
| `extendedKeyUsage`                | `id-kp-serverAuth` |
| `cRLDistributionPoints`           | HTTP URI of the CRL of the issuing Root CA |
| `authorityInfoAccess`             | `id-ad-caIssuers` with the HTTP URI to retrieve the issuing Sub CA certificate, optional additionally `id-ad-ocsp` with the HTTP URI of the OCSP Responder of the Sub CA |
| `qcStatements`                    | **QWAC**: `qcs-QcCompliance`, <br>`qcs-QcPDS` with an https URI to retrieve the PDS, <br>`qcs-QcType` with the value `qct-web`, <br>otherwise not set |
| `precertificate poison extension` | only in pre certificates with `NULL` parameter, otherwise not set |
| `signedCertificateTimestampList`  | at least three SCTs from two different CTLog operators |
| `certificatePolicies`             | according to [Section 7.1.6](#716-certificatepolicies-object-identifier) |




## 7.1.3 Algorithm Object Identifiers



The cryptographic algorithms used comply with the requirements of [ETSI TS 119 312] and [BR].


CA and OCSP signer certificates based on an RSA key use one of the following signature algorithms to sign the certificates, revocation lists and OCSP responses:
- `sha256WithRSAEncryption` (1.2.840.113549.1.1.11) 
- `sha384WithRSAEncryption` (1.2.840.113549.1.1.12)
- `sha512WithRSAEncryption` (1.2.840.113549.1.1.13)


CAs and OCSP signer based on a P256 ECDSA key use the signature algorithm `ecdsa-with-SHA256` (1.2.840.10045.4.3.2) to sign certificates, revocation lists and OCSP responses .


CAs and OCSP signer based on a P384 ECDSA key use the signature algorithm `ecdsa-with-SHA384` (1.2.840.10045.4.3.3) to sign certificates, revocation lists, and OCSP responses .


CAs and OCSP signer based on a P521 ECDSA key use the signature algorithm `ecdsa-with-SHA512` (1.2.840.10045.4.3.4) to sign certificates, revocation lists, and OCSP responses.


Certificates based on RSA keys include `rsaEncryption` (1.2.840.113549.1.1.1) with a `NULL` parameter in the `subjectPublicKeyInfo`.


Certificates based on EC keys contain `ecPublicKey` (1.2.840.10045.2.1) without the `NULL` parameter and, depending on the curve used, one of the following values in the `subjectPublicKeyInfo`:
- P256: `prime256v1` (1.2.840.10045.3.1.7)
- P384: `secp384r1` (1.3.132.0.34)
- P521: `secp521r1`(1.3.132.0.35)


The coding is carried out according to [BR] chap. 7.1.3.




## 7.1.4 Name Forms



The following attributes are set in the `subjectDN` of Root CA certificates: 

| **Attribute**            | **Description** |
| :---                     | :---            |
| `commonName`             | is composed of *Telekom Security*, the purpose of use (certificate and key type) and the year of issue, e.g., *Telekom Security TLS RSA Root 2023*|
| `organization`           | *Deutsche Telekom Security GmbH* |
| `countryName`            | *DE* |

The `subjectDN` of all Telekom Security Root CAs are unique and correspond exactly to the `issuerDN` of the Sub CA certificates and revocation lists issued by them.


The following attributes are set in the `subjectDN` of Sub CA certificates: 

| **Attribute**            | **Description** |
| :---                     | :---            |
| `commonName`             | is composed of *Telekom Security*, the purpose of use (certificate and key type), the year of issue and, if applicable, an additional identifier to distinguish between several certificates with the same purpose and year of issue, e.g., *Telekom Security OV RSA CA 26A*|
| `organizationIdentifier` | *NTRDE-DER3201.HRB15241* |
| `organization`           | *Deutsche Telekom Security GmbH* |
| `countryName`            | *DE* |

The `subjectDN` of a Sub CA corresponds exactly to the `issuerDN` of the certificates and revocation lists issued by it.


The following attributes are set in the `subjectDN` of TLS certificates in the order and encoding according to [BR] chap. 7.1.4.2:  
 
| **Attribute**             | **Description** |
| :---                      | :---            |
| `commonName`              | exactly one `dNSName` (character-by-character copy), which is also contained in the subjectAltName |
| `localityName`            | **OV**: place of the organization's registered office |
| `postalCode`              | **OV**: postal code of the organization's registered office |
| `organizationIdentifier`  | **QWAC**: registration number of the organization in accordance with [7.1.4.1] | 
| `organizationName`        | **OV**: name of the organization |
| `countryName`             | **OV**: ISO 3166-1 country code of the country of the organization's registered office |


**`organizationIdentifier`**  
If there is a registration number for the organization listed in the certificate and the `organizationIdentifier` is to be set, it is set as follows: 
- three characters for the registration scheme (**VAT**, **LEI** or **NTR**)  
- Country code
  - Two characters ISO 3166-1 country code if registration is done at national level (VAT, NTR)
  - Two characters of ISO 3166-1 country code + up to 3 characters of ISO 3166-2 code for state/province if registration is done at state/province level (VAT, NTR)
  - *XG* if LEI is used as a reference
- a hyphen ("-") 
- Reference assigned according to the registration scheme

For certificates for Government Entities that do not have one of the above registration numbers, **GOV** is used as the registration scheme and the `organizationIdentifier` is set as follows: 
- GOV for the registration scheme
- Country code
  - two characters ISO 3166-1 country code, if it is a federal entity, or
  - two characters of ISO 3166-1 country code + up to 3 characters of ISO 3166-2 code for the state/province if it is a state/province-level entity. 

Note on the NTR registration scheme: 
Since the registration numbers are not unique in Germany, the *EUID* is used here to set the `organizationIdentifiers`.


The `commonNames` in sub-CA certificates consist of "Telekom Security" <certificate type> "CA" <year of issuance> and, if applicable, <distinguisher> (if there are multiple identical CAs issued in the same year), e.g., "Telekom Security OV RSA qualified CA 25" or "Telekom Security OV RSA CA 26A".




## 7.1.5 Name Constraints



`nameConstraints` are not set.




## 7.1.6 certificatePolicies Object Identifier


No stipulation.



## 7.1.7 Usage of policyConstraints Extension



`policyConstraints` are not set.




## 7.1.8 policyQualifiers Syntax and Semantics



`policyQualifier` are set with the content specified in [Section 7.1.6](#716-certificatepolicies-object-identifier).




## 7.1.9 Processing Semantics for certificatePolicies



Since `certificatePolicies` are not marked as critical, it is at the discretion of relying parties to evaluate them.




## 7.2 CRL Profile



All revocation lists comply with [RFC5280].


Algorithms listed in [Section 7.1.3](#713-algorithm-object-identifiers) are used to sign the revocation lists.




## 7.2.1 Version Number



All revocation lists are issued in X.509 Version 2 format.




## 7.2.2 CRL and CRL Entry Extensions



All revocation lists contain the CRL extensions `authorityKeyIdentifier` and `cRLNumber`.


If expired certificates are not removed from the revocation list, the revocation list additionally contains the extension `expiredCertsOnCRL`.
The list of [Public CAs] indicates for each CA whether this extension is set in the CRLs issued by the CA or not.


CARLs always contain the CRL entry extension `reasonCode`.


CRLs only contain the CRL entry extension `reasonCode` if one of the following revocation reasons is present (see also [Section 4.9.1.2](#4912-reasons-for-revoking-a-subscriber-certificate)):
- `keyCompromise`
- `privilegeWithdrawn`
- `cessationOfOperation`
- `affiliationChanged`
- `superseded`


All extensions are not marked as critical.




## 7.3 OCSP Profile



All OCSP responses meet the requirements of [RFC6960] and are signed by a delegated OCSP signer whose certificate was issued by the CA that also issued the certificate to be validated.


The OCSP signer certificates include the extension `id-pkix-ocsp-nocheck`, `cRLDistribution-Points` and `id-ad-ocsp` in `authorityInfoAccess` are not set.


The algorithms listed in [Section 7.1.3](#713-algorithm-object-identifiers) are used to sign OCSP responses.


OCSP responses for revoked certificates include the `revocationReason` in the `revokedInfo`. Regarding the revocation reasons, the provisions set out in [Section 7.2.2](#722-crl-and-crl-entry-extensions) apply.




## 7.3.1 Version Number



OCSP is used in version 1 according to [RFC6960].




## 7.3.2 OCSP Extensions



The extension `reasonCode` according to [RFC5280] Chap. 5.3.1 is not set.




## 8 Compliance Audit and Other Assessments



## 8.1 Frequency or Circumstances of Assessment



## 8.1.1 Internal Audits



Throughout the entire lifecycle, the Trust Services are regularly audited by internal auditors. The audits relate, among other things, to organizational aspects such as the revision and timeliness of documents, maintaining expertise, relevant changes, handling findings from internal and external audits, etc. In addition, the specific implementation of individual aspects from internal and external requirements and specifications is also checked on a random basis.


In addition to ongoing random technical checks of certificates using suitable lint tools, at least 3% of the certificates issued  (but no fewer than 30 certificates) are checked quarterly. These checks include, in addition to basic plausibility checks, content checks (information in `commonName`, `organizationName`, `organizationIdentifier`, etc.) and process checks (validation steps, checks on powers of attorney and identity verification, etc.).




## 8.1.2 External Audits



The Trust Services are audited in an uninterrupted sequence of audits at intervals of no more than one year each, from the creation of a CA key pair until its destruction and withdrawal of trust by auditors according to [Section 8.2](#82-identityqualifications-of-assessor) and [Section 8.3](#83-assessors-relationship-to-assessed-entity) according to an audit scheme listed in [Section 8.4](#84-topics-covered-by-assessment).




## 8.1.3 Audits of Subcontractors and Delegated Third Parties



Delegated third parties are checked at least annually for compliance with the requirements of this CP/CPS and, if applicable, other requirements arising from concluded agreements (e.g., RA agreements).




## 8.2 Identity/Qualifications of Assessor



Internal auditors who conduct internal Audits according to [Section 8.1.1](#811-internal-audits) as well as audits of subcontractors and delegated third parties according to [Section 8.1.3](#813-audits-of-subcontractors-and-delegated-third-parties) have sufficient experience regarding auditing, PKI technologies, and processes.


The external auditors conducting the audits according to [Section 8.1.2](#812-external-audits) are qualified auditors who possess the following qualifications and skills:
- They are independent of the trust service provider.  
- They are capable of carrying out tests in accordance with the relevant ETSI standards.  
- They are competent in auditing PKI technologies, information security tools and techniques, information technology and security audits, as well as third-party verification functions. 
- They receive annual training on the above-mentioned topics.  
- They are bound by law, government regulations, or professional code of ethics.

The Conformity Assessmnet Body
- is accredited by *Deutsche Akkreditierungsstelle DAkkS* in accordance with ISO 17065 applying the requirements specified in [ETSI EN 319 403],
- is member of the *Accredited Conformity Assessment Bodies‘ Council (ACAB’c)*
- maintains professional Liability/Errors & Omissions insurance with sufficient coverage




## 8.3 Assessor's Relationship to Assessed Entity



For internal auditors conducting audits according to [Section 8.1.1](#811-internal-audits) and [Section 8.1.3](#813-audits-of-subcontractors-and-delegated-third-parties), the role separation according to [Section 5.2.4](#524-roles-requiring-separation-of-duties) is taken into account.


External auditors conducting audits according to [Section 8.1.2](#812-external-audits) are independent of Telekom Security and the audited Trust Services.




## 8.4 Topics Covered by Assessment



The trust services are audited according to the policies *DVCP* or *OVCP* as specified in [ETSI EN 319 411-1] or, in the case of QWAC, in addition to *OVCP* according to *QNCP-w* as specified in [ETSI EN 319 411-2] in the current version. The scope of the audit includes all PKI hierarchies within which TLS certificates are issued.   
**QWAC** Based on the ETSI audits, the conformity of qualified Trust Services to [eIDAS] is checked by a conformity assessment body.




## 8.5 Actions Taken as a Result of Deficiency



Deficiencies are eliminated within deadlines set by the auditors.


Deficiencies that violate [BR], [SBR], [MSTRP], [MRSP], [GCRPP], [ARPP], or [CCADB] will be published in Bugzilla within at least 72 hours in the form of a *Preliminary Bug*. The auditors and, if required by the respective Root Store Policies, the affected Root Store operators will be notified of the new bug in Bugzilla by email. 
If the deficiency results in a misissuance of certificates, the affected certificates will be revoked taking into account the reasons and deadlines for revocation according to [Section 4.9.1](#491-circumstances-for-revocation).




## 8.6 Communication of Results



Links to audit attestations created and published by external auditors in accordance with [CCADB#5.2] will be published in the CCADB within three months after the end of the audit.


The certificates for the ETSI certifications, or in the case of qualified Trust Services, the declarations of conformity to [eIDAS]  are published in the [PKI-Repository].


Telekom Security or the Conformity Assessment Body on behalf of Telekom Security submits the Conformity Assessment Reports pursuant to [Section 8.1.2](#812-external-audits) to the *Federal Office for Information Security (BSI)* as supervisory body within three days of receipt.




## 9 Other Business and Legal Matters



## 9.1 Fees



## 9.1.1 Certificate Issuance or Renewal Fees



The costs for certificates can be found in [AGB], provided they are standard products. Otherwise, the costs for certificates are regulated in the customer contracts and are not public.




## 9.1.2 Certificate Access Fees


No stipulation.



## 9.1.3 Revocation or Status Information Access Fees



Status information is provided free of charge.




## 9.1.4 Fees for Other Services



By default, no additional chargeable services are provided; customer-specific additional services, if offered, are regulated in the customer contracts.




## 9.1.5 Refund Policy



Any refunds are regulated in [AGB], provided it refers to standard products. Otherwise, possible refunds are regulated in the customer contracts and are not public.




## 9.2 Financial Responsibility



## 9.2.1 Insurance Coverage



Telekom Security has adequate liability insurance for the qualified Trust Services in accordance with the requirements of [eIDAS] Article 24.




## 9.2.2 Other Assets



Telekom Security, as a wholly owned subsidiary of Deutsche Telekom AG, has the financial stability and resources required for a CP/CPS-compliant operation, including a planned discontinuation according to [Section 5.8](#58-ca-or-ra-termination).




## 9.2.3 Insurance or Warranty Coverage for End Entities


No stipulation.



## 9.3 Confidentiality of Business Information



## 9.3.1 Scope of Confidential Information



All information in the context of the Trust Services is considered confidential unless it has been explicitly
classified as non-confidential information in accordance with [Section 9.3.2](#932-information-not-within-the-scope-of-confidential-information).




## 9.3.2 Information Not Within the Scope of Confidential Information



All information listed in [Section 2.1](#21-repositories) and [Section 2.2](#22-publication-of-certification-information) as well as all information in published certificates is not classified as confidential.




## 9.3.3 Responsibility to Protect Confidential Information



Telekom Security is subject to Deutsche Telekom's group-wide guidelines regarding the handling of confidential information, and all employees are required to comply with them.     
Contracted third parties are contractually obliged to protect information in accordance with the requirements of these policies.




## 9.4 Privacy of Personal Information



## 9.4.1 Privacy Plan



To meet all requirements of the [GDPR], Deutsche Telekom has established group-wide guidelines for handling personal data with corresponding protection classes.  
Subscribers, and, if applicable, other affected persons, are informed about the data collected and have to consent to processing and, if applicable, publishing the data.
Only personal data necessary to provide the service is collected and retained only for the defined period. The data is not used for other purposes.  
Appropriate technical and organizational measures are taken to protect personal data from unauthorized processing and loss, as well as to maintain its integrity and confidentiality.  
The [Privacy Policy] is published on Telekom Security's website.




## 9.4.2 Information Treated as Private



All personal data that is not to be published in certificates or has already been published elsewhere is classified as confidential.




## 9.4.3 Information Not Deemed Private



All personal data not covered by [Section 9.4.2](#942-information-treated-as-private) will not be classified as confidential.




## 9.4.4 Responsibility to Protect Private Information



All employees of Telekom Security are obliged to comply with the Group's requirements and legal regulations regarding the handling of personal data. Contracted third parties are also contractually obliged to comply with the requirements.




## 9.4.5 Notice and Consent to Use Private Information



All personal data according to [Section 9.4.2](#942-information-treated-as-private) will be processed solely after information and consent from the individual concerned.




## 9.4.6 Disclosure Pursuant to Judicial or Administrative Process



Telekom Security discloses data covered by [Section 9.4.2](#942-information-treated-as-private) only in the context of court or administrative proceedings if disclosure is ordered by law or decision of a court or administrative authority, or serves to enforce legal claims.




## 9.4.7 Other Information Disclosure Circumstances


No stipulation.



## 9.5 Intellectual Property Rights



Legal regulations apply.




## 9.6 Representations and Warranties



## 9.6.1 CA Representations and Warranties



Telekom Security ensures
- to operate the Trust Services reliably, in a trustworthy, and legal manner in accordance with this CPS/CPS, 
- to make the Trust Services accessible as far as possible without discrimination to all applicants who commit to fulfilling their obligations set out in the Terms of Use, 
- retain overall responsibility for compliance with this CP/CPS, even if activities are outsourced to third parties, e.g., providers of trusted service components or external RAs. 
- to contractually agree with third-party service providers on their duties and the associated procedures, responsibilities, and liability terms,
- to use only third-party trust service components that meet the security and functionality requirements imposed on them, 
- to use the interfaces to third-party trust service components according to the requirements, 
- to use only third-party data sources for validation (*Qualified Independent Information Source (QIIS)*) according to [Section 3.2.2](#322-authentication-of-organization-identity), after these have been evaluated for reliability, accuracy, and resistance to alteration or falsification, 
- to offer third-party testing opportunities for all certificate types, 
- to issue certificates only if
  - Telekom Security was authorized to issue the certificate, 
  - the applicant is authorized to apply for the certificate with the desired data, 
  - the applicant has confirmed acceptance of the Terms of Use, 
  - the applicant, where applicable, has been identified in accordance with the provisions of this CP/CPS, 
  - the data to be included in the certificate has been validated in accordance with the provisions of this CP/CPS, 
- to revoke certificates if there is a revocation reason in accordance with the provisions of this CP/CPS, 
- to keep contact details, e.g., an email address, available for all subscribers in order to inform them of changes if necessary,
- to publicly provide status services in accordance with the provisions of this CP/CPS around the clock for the specified duration, and
- to make arrangements for the possible termination of Trust Services according to [Section 5.8](#58-ca-or-ra-termination) and the termination plan.




## 9.6.2 RA Representations and Warranties



The representations and warranties of the external RAs are contractually agreed with them, where applicable, taking into account the following aspects of these CP/CPS: 
- application processing according to [Section 4](#4-certificate-life-cycle-operational-requirements), 
- organizational measures [Section 5.2](#52-procedural-controls), 
- personnel measures according to [Section 5.3](#53-personnel-controls),  
- archiving of documents according to [Section 5.5](#55-records-archival),  
- technical measures according to [Section 6.5](#65-computer-security-controls), 
- data protection requirements according to [Section 9.4](#94-privacy-of-personal-information).




## 9.6.3 Subscriber Representations and Warranties



The representations and warranties of subscribers are set out in the terms of use in the form of a PDS according to [ETSI EN 319 411-1] Annex A, see [TOU TLS].




## 9.6.4 Relying Party Representations and Warranties


No stipulation.



## 9.6.5 Representations and Warranties of Other Participants


No stipulation.



## 9.7 Disclaimers of Warranties


No stipulation.



## 9.8 Limitations of Liability


No stipulation.



## 9.9 Indemnities


No stipulation.



## 9.10 Term and Termination of this CP or a CPS



## 9.10.1 Term


No stipulation.



## 9.10.2 Termination


No stipulation.



## 9.10.3 Effect of Termination and Survival


No stipulation.



## 9.11 Individual Notices and Communications with Participants


No stipulation.



## 9.12 Amendments to this CP or a CPS



## 9.12.1 Procedure for Amendment


No stipulation.



## 9.12.2 Notification Mechanism and Period


No stipulation.



## 9.12.3 Circumstances under which OID Must Be Changed


No stipulation.



## 9.13 Dispute Resolution Provisions


No stipulation.



## 9.14 Governing Law


No stipulation.



## 9.15 Compliance with Applicable Law


No stipulation.



## 9.16 Miscellaneous Provisions



## 9.16.1 Entire Agreement


No stipulation.



## 9.16.2 Assignment


No stipulation.



## 9.16.3 Severability


No stipulation.



## 9.16.4 Enforcement (Attorneys' Fees and Waiver of Rights)


No stipulation.



## 9.16.5 Force Majeure


No stipulation.



## 9.17 Other Provisions


No stipulation.





[Abbreviations]: https://github.com/telekom-security/trustcenter/public/abbreviations.md
[Abkürzungen]: https://github.com/telekom-security/trustcenter/public/abkuerzungen.md
[ACAP]: https://www.apple.com/certificateauthority/ca_program.html
[ACTP]: https://support.apple.com/en-us/103214
[AGB]: https://www.telekom.de/agb#/searchText/Magenta%20Security
[ARPP]: https://github.com/apple/apple-root-program/blob/main/policy.md
[BR]: https://cabforum.org/working-groups/server/baseline-requirements/documents/
[BR#3.2.2.4]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#3224-validation-of-domain-authorization-or-control
[BR#3.2.2.4.4]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#32244-email-to-a-constructed-address
[BR#3.2.2.4.7]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#32247-dns-change
[BR#3.2.2.4.8]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#32248-ip-address
[BR#3.2.2.4.12]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322412-validating-applicant-as-a-domain-contact
[BR#3.2.2.4.13]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322413-email-to-dns-caa-contact
[BR#3.2.2.4.14]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322414-email-to-dns-txt-contact
[BR#3.2.2.4.16]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322416-phone-contact-with-dns-txt-record-phone-contact
[BR#3.2.2.4.17]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322417-phone-contact-with-dns-caa-phone-contact
[BR#3.2.2.4.18]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322418-agreed-upon-change-to-website-v2
[BR#3.2.2.4.19]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322419-agreed-upon-change-to-website---acme
[BR#3.2.2.4.20]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322420-tls-using-alpn
[BR#3.2.2.4.21]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322421-dns-labeled-with-account-id---acme
[BR#3.2.2.4.22]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#322422-dns-txt-record-with-persistent-value
[BR#3.2.2.8]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#3228-caa-records
[BR#3.2.2.8.1]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#32281-dnssec-validation-of-caa-records
[BR#3.2.2.9]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#3229-multi-perspective-issuance-corroboration
[BR#5.7.1.2]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#5712-mass-revocation-plans
[BR#7.1.3]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#713-algorithm-object-identifiers
[BR#7.1.4.2]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#7142-subject-attribute-encoding
[BR#9.16.3]: https://github.com/cabforum/servercert/blob/main/docs/BR.md#9163-severability
[CABF]: https://cabforum.org/
[CCADB IRG]: https://www.ccadb.org/cas/incident-report
[CCADB]: https://www.ccadb.org/policy
[CCADB#5.2]: https://www.ccadb.org/policy#52-audit-statement-content
[Certificate Misuse Report]: https://www.telesec.de/en/service/contact/report-certificate-abuse
[CP/CPS QSCD]: https://github.com/telekom-security/trustcenter/public/cps-qscd.md
[CP/CPS S/MIME]: https://github.com/telekom-security/trustcenter/public/cps-smime.md
[CP/CPS TLS]: https://github.com/telekom-security/trustcenter/public/cps-tls.md
[CP/CPS VPKI]: https://github.com/telekom-security/trustcenter/public/cps-vpki.md
[Datenschutz-Policy]: https://www.telesec.de/de/datenschutz
[Definitionen]: https://github.com/telekom-security/trustcenter/public/definitionen.md
[Definitions]: https://github.com/telekom-security/trustcenter/public/definitions.md
[DSGVO]: https://eur-lex.europa.eu/legal-content/DE/TXT/PDF/?uri=CELEX:32016R0679
[ECCG]: https://certification.enisa.europa.eu/publications/eucc-guidelines-cryptography_en
[eIDAS]: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018&qid=1784650574618
[eIDAS#24]: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018&qid=1784650574618#art_24
[eIDAS#26]: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018&qid=1784650574618#art_26
[eIDAS#29]: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018&qid=1784650574618#art_29
[eIDAS#30]: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018&qid=1784650574618#art_30
[eIDAS#36]: https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02014R0910-20241018&qid=1784650574618#art_36
[ETSI EN 319 401]: https://www.etsi.org/deliver/etsi_en/319400_319499/319401/
[ETSI EN 319 403]: https://www.etsi.org/deliver/etsi_en/319400_319499/319403/
[ETSI EN 319 411-1]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941101/
[ETSI EN 319 411-2]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941102/
[ETSI EN 319 412-1]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941201/
[ETSI EN 319 412-2]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941202/
[ETSI EN 319 412-3]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941203/
[ETSI EN 319 412-4]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941204/
[ETSI EN 319 412-5]: https://www.etsi.org/deliver/etsi_en/319400_319499/31941205/
[ETSI TS 119 312]: https://www.etsi.org/deliver/etsi_ts/119300_119399/119312/
[ETSI TS 119 411-6]: https://www.etsi.org/deliver/etsi_ts/119400_119499/11941106/
[ETSI TS 119 461]: https://www.etsi.org/deliver/etsi_ts/119400_119499/119461/
[ETSI]: https://www.etsi.org/
[GCCTP]: https://googlechrome.github.io/CertificateTransparency/ct_policy.html
[GCRPP]: https://g.co/chrome/root-policy
[GDPR]: https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32016R0679
[github]: https://github.com/telekom-security/trustcenter/public
[Google G-Suite]: https://knowledge.workspace.google.com/admin/gmail/advanced/s-mime-certificate-profiles
[ISI LANA]: https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/ISI-Reihe/isi-reihe_node.html
[Mozilla CT Policy]: https://wiki.mozilla.org/SecurityEngineering/Certificate_Transparency#CT_Policy
[MRSP]: https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/
[MSTRP]: https://github.com/TrustedRootProgram/Program-Requirements/
[NCSSR]: https://cabforum.org/working-groups/netsec/documents/
[PKI-Repository]: https://www.telesec.de/de/service/downloads/pki-repository
[Public CAs]: https://github.com/telekom-security/trustcenter/public/publiccas.md
[Privacy Policy]: https://www.telesec.de/en/privacy-policy
[QSCD-CAs]: https://github.com/telekom-security/trustcenter/public/qscdcas.md
[RFC2119]: https://datatracker.ietf.org/doc/html/rfc2119
[RFC3279]: https://datatracker.ietf.org/doc/html/rfc3279
[RFC3492#6.3]: https://datatracker.ietf.org/doc/html/rfc3492#section-6.3
[RFC3647#6]: https://datatracker.ietf.org/doc/html/rfc3647#section-6
[RFC3647]: https://datatracker.ietf.org/doc/html/rfc3647
[RFC3986]: https://datatracker.ietf.org/doc/html/rfc3986
[RFC4055]: https://datatracker.ietf.org/doc/html/rfc4055
[RFC4491]: https://datatracker.ietf.org/doc/html/rfc4491
[RFC5019]: https://datatracker.ietf.org/doc/html/rfc5019
[RFC5280]: https://datatracker.ietf.org/doc/html/rfc5280
[RFC5280#4.2.1.1]: https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.1
[RFC5280#4.2.1.12]: https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.12
[RFC5280#5.3.1]: https://datatracker.ietf.org/doc/html/rfc5280#section-5.3.1
[RFC5480]: https://datatracker.ietf.org/doc/html/rfc5480
[RFC5753]: https://datatracker.ietf.org/doc/html/rfc5753
[RFC5756]: https://datatracker.ietf.org/doc/html/rfc5756
[RFC5758]: https://datatracker.ietf.org/doc/html/rfc5758
[RFC5952#4]: https://datatracker.ietf.org/doc/html/rfc5952#section-4
[RFC6960]: https://datatracker.ietf.org/doc/html/rfc6960
[RFC6960#4.4.8]: https://datatracker.ietf.org/doc/html/rfc6960#section-4.4.8
[RFC6962]: https://datatracker.ietf.org/doc/html/rfc6962
[RFC8692]: https://datatracker.ietf.org/doc/html/rfc8962
[RFC8813]: https://datatracker.ietf.org/doc/html/rfc8813
[RFC8823]: https://datatracker.ietf.org/doc/html/rfc8823
[SBR]: https://github.com/cabforum/smime/blob/main/SBR.md
[SBR#3.2.2]: https://github.com/cabforum/smime/blob/main/SBR.md#322-validation-of-mailbox-authorization-or-control
[SBR#3.2.2.1]: https://github.com/cabforum/smime/blob/main/SBR.md#3221-validating-authority-over-mailbox-via-domain
[SBR#3.2.2.2]: https://github.com/cabforum/smime/blob/main/SBR.md#3222-validating-control-over-mailbox-via-email
[SBR#3.2.2.3]: https://github.com/cabforum/smime/blob/main/SBR.md#3223-validating-applicant-as-operator-of-associated-mail-servers
[SBR#3.2.2.4]: https://github.com/cabforum/smime/blob/main/SBR.md#3224-validating-control-over-mailbox-using-acme-extensions
[SBR#4.2.2.1]: https://github.com/cabforum/smime/blob/main/SBR.md#4221-certification-authority-authorization
[SBR#4.2.2.1.1]: https://github.com/cabforum/smime/blob/main/SBR.md#42211-dnssec-validation-of-caa-records
[SBR#4.2.2.2]: https://github.com/cabforum/smime/blob/main/SBR.md#4222-multi-perspective-issuance-corroboration
[SBR#9.16.3]: https://github.com/cabforum/smime/blob/main/SBR.md#9163-severability
[S/MIME-CAs]: https://github.com/telekom-security/trustcenter/public/smimecas.md
[SÜG]: https://www.gesetze-im-internet.de/s_g/
[TLS-CAs]: https://github.com/telekom-security/trustcenter/public/tlscas.md 
[TOU QSCD]: https://github.com/telekom-security/trustcenter/public/tou-qscd.md
[TOU S/MIME]: https://github.com/telekom-security/trustcenter/public/tou-smime.md
[TOU TLS]: https://github.com/telekom-security/trustcenter/public/tou-tls.md
[TOU VPKI]: https://github.com/telekom-security/trustcenter/public/tou-vpki.md
[TR-02102-1]: https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/technische-richtlinien_node.html
[TR-03145]: https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/technische-richtlinien_node.html
[VDG]: https://www.gesetze-im-internet.de/vdg/
[VDG§12]: https://www.gesetze-im-internet.de/vdg/__12.html
[VDV]: https://www.gesetze-im-internet.de/vdv/
[VPKI Policy]: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/VerwaltungsPKI/Certificate_Policy_2024.html
[VPKI-CAs]: https://github.com/telekom-security/trustcenter/public/vpkicas.md
[VSA]: https://www.bsi.bund.de/DE/Themen/Oeffentliche-Verwaltung/Geheimschutz/Geheimschutzberatung/VorschriftenStandards/vorschriftenstandards_node.html
[X500]: https://www.itu.int/rec/t-rec-x.500/en
[X509]: https://www.itu.int/rec/t-rec-x.509/en
[Zertifikatsmissbrauchsmeldung]: https://www.telesec.de/en/service/contact/report-certificate-abuse
[Zertifikatssuche]: https://www.telesec.de/de/service/allgemein/zertifikatssuche-mittels-email

