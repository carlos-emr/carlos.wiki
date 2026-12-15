# `carlos.properties` reference

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration) / [Server configuration](Server-configuration-reference)

This reference covers the **334 active keys** in the CARLOS `2026.08.0-beta11` bundled `carlos.properties` and selected opt-in entries shown as commented assignments in that file. It applies to the Debian package and to deployments using the same WAR. Read the [bundled source](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/resources/carlos.properties) for long literal values and the [package guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) for installation details.

**On this page:** [How values are chosen](#how-values-are-chosen) · [Bundled settings](#bundled-settings) · [Opt-in settings](#opt-in-settings) · [Other supported overrides](#other-supported-overrides) · [Change and verify](#change-and-verify)

## How values are chosen

The application loads the bundled file first, then overlays the operator file at `/etc/carlos-emr/carlos.properties`. **Bundled default** below means the value used when that key is absent from the operator override, not when the key is removed from both files. An empty string is a real bundled value. The package starts with a copy of the bundled file and `carlos-ctl init-config` writes installation values into it; inspect the installed file before editing. Boolean switches commonly use `true`/`false`, `yes`/`no`, or `on`/`off` as shown. The `CarlosProperties.isPropertyActive` helper recognizes `true`, `yes`, and `on` case insensitively, but other consumers can compare exact text, so keep the documented spelling.

**Site values:** Database identity and password, province, document root, and DrugRef endpoint must match the installation. The bundled `db_password` and several HCV/keystore values are examples, not credentials for a deployment. The package installer supplies its own values; never copy examples into production. Preserve the original `encryption.util.secret.key` for every deployment. See [startup requirements](Server-configuration-reference#before-a-restart). MCEDT and eConsult require additional values only when those integrations are enabled.

**Formats:** “Text or code” and “comma-separated values” mean the application accepts a configured string; the permitted codes may come from clinic data or an external service. A path or URL must resolve to a resource the application can access. For very long bundled text and regular expressions, follow the source link rather than copying a truncated value. Some bundled entries are retained for legacy compatibility; presence in the file alone does not mean a current feature reads them.

## Bundled settings

### Database, migrations, and services

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `confidentiality_statement.v1` | Notice printed on clinical output. | Text; later `.vN` keys supersede earlier versions | Bundled printed notice (full text in source) |
| `DEFAULT_FAX_COVERPAGE_COMMENT` | Default comment on fax cover pages. | Text or code; see purpose | `This fax contains confidential patient information and should only be viewed by the intended recipient(s)` |
| `db_name` | Database schema and JDBC compatibility flags. | Database name followed by required JDBC query parameters | `carlos?zeroDateTimeBehavior=round&useOldAliasMetadataBehavior=true&jdbcCompliantTruncation=false`; **set to the site value** |
| `QUERY_BY_EXAMPLE_ENABLED` | Allow authorized read-only query-by-example access. | `true` or `false` | `true` |
| `db_username` | Application database user. | Text or code; see purpose | `root`; **set to the site value** |
| `db_password` | Application database password. | Site database password | **Set a site value**; bundled example is not usable guidance |
| `db_type` | Database engine. | `mysql` for the packaged installation | `mysql` |
| `db_driver` | JDBC driver class. | JDBC driver class name | `org.mariadb.jdbc.Driver` |
| `db_uri` | JDBC connection prefix. | JDBC URL prefix | `jdbc:mariadb://localhost/` |
| `db_max_active` | Maximum active database pool connections. | Integer | `32` |
| `db_max_idle` | Maximum idle pool connections. | Integer | `8` |
| `db_max_wait` | Pool wait timeout in milliseconds. | Integer | `20000` |
| `db_log_abandoned` | Log abandoned pool connections. | `true` or `false` | `true` |
| `db_remove_abandoned` | Reclaim abandoned pool connections. | `true` or `false` | `true` |
| `db_remove_abandoned_timeout` | Seconds before reclaiming abandoned connections. | Integer | `360` |
| `db_validationQuery` | SQL used to validate a pool connection. | Text or code; see purpose | `select 1` |
| `carlos.flyway.onBoot` | Schema action at application startup. | `off`, `validate`, or `migrate` | `off` |
| `carlos.flyway.locations` | Migration locations; province location follows common. | Comma-separated classpath locations | `classpath:db/migration/common,classpath:db/migration/on` |
| `hibernate.dialect` | SQL dialect used by Hibernate. | Hibernate dialect class | `io.github.carlos_emr.carlos.util.persistence.OscarMySQL5Dialect` |
| `hibernate.generate_statistics` | Collect Hibernate statistics. | `true` or `false` | `false` |
| `hibernate.show_sql` | Log SQL generated by Hibernate. | `true` or `false` | `false` |
| `drugref_url` | Drug reference service endpoint. | URL | `http://localhost:8080/drugref2/DrugrefService`; **set to the site value** |
| `drugref_route_search` | Show the drug route search. | `on` or `off` | `off` |
| `drugref_route` | Additional route choices for drug search. | Comma-separated values or text | `topical,intravenous,disinfectant` |

### Clinical and document storage

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `dxResearch_coding_sys` | Coding systems in diagnosis research. | Comma-separated values or text | `icd9,ichppccode` |
| `RX_ALLERGY_CHECKING` | Check allergies while prescribing. | `yes` or `no` | `yes` |
| `RX_INTERACTION_LOCAL_DRUGREF_REGIONAL_IDENTIFIER` | Use regional identifier for interaction checks. | `yes` or `no` | `no` |
| `RXFAX` | Print fax number on prescriptions. | `yes` or `no` | `yes` |
| `FORMS_PROMOTEXT` | Legacy forms footer; current property accessor returns blank. | Optional text or path; see purpose | Empty string |
| `RENAL_DOSING_DS` | Show renal dosing decision support. | `yes` or `no` | `yes` |
| `PREVENTION` | Enable prevention functions. | `yes` or `no` | `yes` |
| `IMMUNIZATION_IN_PREVENTION` | Show immunizations in prevention. | `yes` or `no` | `yes` |
| `BASE_DOCUMENT_DIR` | Root for runtime document directories. | Absolute path or route | `/var/lib/CarlosDocument/`; **set to the site value** |
| `FAX_INCOMING_DIR` | Inbound fax quarantine directory. | Optional text or path; see purpose | Empty; uses `BASE_DOCUMENT_DIR/fax-incoming` when available |
| `log.purge.outputdir` | Directory for purge output. | Absolute path or route | `/var/lib/CarlosDocument/carlos/document/` |
| `log.purge.daysfromnowtopurge` | Age threshold for log purge. | Integer days or blank | Empty (no threshold configured) |
| `PREVENTION_FILE` | Prevention decision support rules. | Absolute `.drl` path or `classpath:` resource; blank uses fallback | Empty; uses database rules, then classpath rules |
| `WAF_TRUSTED_PROXY_IPS` | Trusted proxy IP allow list. | Comma-separated IP addresses | Empty list |
| `WAF_TRUSTED_PROXY_CIDRS` | Trusted proxy CIDR allow list. | Comma-separated CIDR ranges | Empty list |
| `INACTIVITY_LIMIT_MINS` | Session idle limit. | Positive integer minutes | `60` |
| `sec.token.manager` | Optional security token manager identifier. | Optional text or path; see purpose | Empty (no manager configured) |
| `APPT_SHOW_FULL_NAME` | Show full name on appointment view. | `true` or `false` | `false` |
| `display_timeline` | Show timeline. | `true` or `false` | `true` |
| `WORKFLOW` | Enable workflow module. | `yes` or `no` | `no` |
| `view.appointmentdaysheetbutton` | Show appointment day sheet button. | `on` or `off` | `off` |
| `DOCUMENT_DIR` | Primary document store. | Absolute path or route | `/var/lib/CarlosDocument/carlos/document/` |
| `DOCUMENT_DOWNLOAD_METHOD` | Legacy document delivery flag; migration mapping drops it. | Bundled `stream`; no current package override needed | `stream` |
| `RA_FORWORD` | Ontario remittance advice upload route. | Absolute path or route | `/billing/CA/ON/ViewGenRA` |
| `TA_FORWARD` | BC teleplan advice upload route. | Absolute path or route | `/billing/CA/BC/ViewGenTA` |
| `PGP_BIN` | PGP executable for demographic export. | Absolute path or route | `/usr/bin/pgpgpg` |
| `PGP_CMD` | PGP encryption option. | PGP command arguments | `-e` |
| `PGP_KEY` | Recipient key for encrypted export. | Text or code; see purpose | Bundled placeholder; **set recipient key for encrypted export** |
| `PGP_ENV` | PGP home assignment. | Environment assignment for PGP | `GNUPGHOME=/usr/local/gnupg/` |
| `demographic.export.encryptedOnly` | Require encrypted demographic exports. | `true` or `false` | `true` |
| `Vendor_Product` | HL7 vendor and product identification. | Comma-separated values or text | `OSCARMcMaster, OSCARMcMaster ver11` |
| `Support_Contact` | HL7 support contact. | Comma-separated values or text | `Jay Gallagher (905-525-9140 ext28517, jay@jayweb.ca)` |
| `ontariomd_cds_diabetes_link` | OntarioMD diabetes schema link. | URL | `https://www.ontariomd.ca/cms/xml/ontariomd_cds_diabetes.xsd` |
| `hl7_a04_build_dir` | Directory for generated HL7 A04 messages. | Absolute path or route | `/var/lib/adt/` |
| `HL7_A04_GENERATION` | Generate HL7 A04 messages. | `true` or `false` | `false` |

### Billing and clinic defaults

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `isNewONbilling` | Enable the newer Ontario billing screen. | `true` or `false` | `true` |
| `TESTING` | Show invoice reports on the billing admin page. | `yes` or `no` | `yes` |
| `SOB_CHECKALL` | Select all codes when updating billing prices. | `yes` or `no` | `yes` |
| `billregion` | Provincial billing system. | ON, BC, or AB | `ON`; **set to the site value** |
| `billcenter` | Ontario billing center code. | Text or code; see purpose | `G` |
| `default_view` | Default billing view. | Text or code; see purpose | `MFP` |
| `clinic_view` | Clinic view number. | Code or identifier text | `3866` |
| `clinic_no` | Clinic billing number. | Code or identifier text | `3821` |
| `inPatient` | Fill admission date automatically on billing screen. | `yes` or `no` | `no` |
| `visit_type` | Default visit type for billing. | `Clinic Visit`, `Outpatient Visit`, `Hospital Visit`, `ER`, `Nursing Home`, or `Home Visit` | `Clinic Visit` |
| `visittype` | Default visit type code and label. | Text or code; see purpose | `O\|Physician's office` |
| `visitlocation` | Default visit location code and label. | Text or code; see purpose | `P1\|PEMBERTON` |
| `dataCenterId` | Data center identifier. | Code or identifier text | `00000` |
| `DEFAULT_PAYMENT_METHOD` | Default BC payment method ID from `billing_payment_type`. | Payment method identifier from clinic database | Empty string (no default payment method) |
| `BILLING_SUPERUSER` | Billing superuser provider number. | Integer | `999998` |
| `BILLING_REVIEW_AUTO_PAYMENT` | Populate payment field on billing review. | `yes` or `no` | `no` |
| `invoice_head_logo_doctype` | Document type for invoice letterhead logo. | Text or code; see purpose | `invoice letterhead` |
| `DISABLE_MSP_DX_SYSTEM` | Disable the MSP diagnosis system. | `true` or `false` | `false` |
| `BILLING_DX_REFERENCE` | Show BC billing diagnosis reference. | `yes` or `no` | `yes` |

### Files, security, and scheduling

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `SUPERUSER` | Administrative provider account name. | Text or code; see purpose | `oscardoc` |
| `save_as_xml` | Save forms as XML. | `true` or `false` | `false` |
| `tomcat_path` | Legacy Tomcat installation path. | Absolute path or route | `/usr/local/tomcat/` |
| `project_home` | Application context name. | Text or code; see purpose | `carlos` |
| `backup_path` | Legacy database backup path. | Absolute path or route | `/home/mysql/` |
| `oscarMeasurement_css` | Measurements stylesheet location. | Absolute path or route | `/CarlosDocument/carlos/encounter/oscarMeasurements/styles/` |
| `oscarMeasurement_css_download_method` | Measurements stylesheet delivery method. | Text or code; see purpose | `stream` |
| `login_local_ip` | Local IP prefix for login. | Text or code; see purpose | Empty string |
| `login_max_failed_times` | Failed login threshold. | Integer | `3` |
| `login_max_duration` | Failed login window. | Integer | `10` |
| `password_min_length` | Minimum password length. | Integer | `8` |
| `password_min_groups` | Minimum character groups required. | Integer | `3` |
| `password_pin_min_length` | Minimum PIN length. | Integer | `4` |
| `password_group_lower_chars` | Characters counted as lowercase. | Text or code; see purpose | `abcdefghijklmnopqrstuvwxyz` |
| `password_group_upper_chars` | Characters counted as uppercase. | Text or code; see purpose | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| `password_group_digits` | Characters counted as digits. | Character set | `0123456789` |
| `password_group_special` | Characters counted as special. | Comma-separated values or text | Bundled punctuation character set (full set in source) |
| `refresh.appointmentprovideradminday.jsp` | Refresh interval for appointmentprovideradminday.jsp. | Integer | `180` |
| `refresh.encounterLayout.jsp` | Refresh interval for encounterLayout.jsp. | Integer | `-1` |
| `SINGLE_PAGE_CHART` | Show the single-page chart link on classic appointments. | `true` or `false` | `false` |
| `schedule_templatecode` | Use schedule template codes. | `true` or `false` | `true` |
| `label.1no` | Number of labels in position 1. | Integer | `1` |
| `label.2no` | Number of labels in position 2. | Integer | `1` |
| `label.3no` | Number of labels in position 3. | Integer | `1` |
| `label.4no` | Number of labels in position 4. | Integer | `1` |
| `label.5no` | Number of labels in position 5. | Integer | `1` |
| `label.left` | Left margin for printed labels. | Integer | `200` |
| `label.top` | Top margin for printed labels. | Integer | `24` |
| `label.height` | Printed label height. | Integer | `145` |
| `label.gap` | Gap between printed labels. | Integer | `0` |
| `phoneprefix` | Default phone prefix for new patients. | Text or code; see purpose | `905-` |
| `new_label_print` | Enable the newer label printer view. | `true` or `false` | `false` |
| `receptionist_alt_view` | Size appointment slots by template period for receptionists. | `yes` or `no` | `no` |

### Fax, labs, and decision support

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `FIRST_NATIONS_MODULE` | Enable First Nations module fields. | `true` or `false` | `false` |
| `showRxBandNumber` | Show band number on prescriptions. | `true` or `false` | `false` |
| `clinicLetterheadLogo` | Clinic letterhead image path. | Absolute path or route | `/var/lib/CarlosDocument/carlos-SNAPSHOT/eform/images/UnitSig_PhS_PharmClinic_b282rgb.png` |
| `faxLogoInConsultation` | Logo image path on consultation fax. | Absolute path or route | `/var/lib/CarlosDocument/carlos-SNAPSHOT/eform/images/UnitSig_PhS_PharmClinic_b282rgb.png` |
| `faxLogoInCoverPage` | Include logo on fax cover page. | `true` or `false` | `true` |
| `faxLogo` | Fax logo path. | Optional text or path; see purpose | Empty string |
| `faxPollInterval` | Fax polling interval in milliseconds. | Integer | `60000` |
| `inactive_statuses` | Patient statuses treated as inactive. | Comma-separated values or text | `'IN','DE','IC','ID','MO','FI'` |
| `DX_QUICK_LIST_BILLING_REVIEW` | Show billing review diagnosis quick list. | `yes` or `no` | `yes` |
| `DX_QUICK_LIST_DEFAULT` | Default diagnosis quick list. | Text or code; see purpose | `Chronic Diseases` |
| `HL7TEXT_LABS` | Enable HL7 text lab imports. | `yes` or `no` | `yes` |
| `LAB_NOMATCH_NAMES` | Match incoming HL7 using sex, birth date, and HIN without patient name. | `yes` or `no` | `yes` |
| `HL7_LAB_MEASUREMENT_FILTER` | Regex excluding lab values from automatic measurement mapping. | Java regular expression; empty maps all OBX values | See the full expression in the bundled source. |
| `MAP_BY_IDENTIFIER_AND_NAME` | Map lab values using both OBX identifier and name. | `true` or `false` | `false` |

### Programs and shared care

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `CASEMANAGEMENT` | Case management interface mode. | Text or code; see purpose | `all` |
| `CMESort` | Encounter note sort direction. | `UP` or `DOWN` | `UP` |
| `host` | Host address used by legacy CAISI integration. | Text or code; see purpose | `127.0.0.1` |
| `program` | Legacy program flag. Clinical program management has separate routes. | Keep disabled | `off` |
| `pmm.refer.temporaryAdmission.enabled` | Allow temporary admission in program referrals. | `true` or `false` | `true` |
| `GET_OHIP_INFO` | Collect OHIP number. | `yes` or `no` | `yes` |
| `AUTO_GENERATE_PROVIDER_NO` | Generate provider numbers automatically. | `yes` or `no` | `no` |
| `IS_PIN_ENCRYPTED` | Encrypt PIN values. | `yes` or `no` | `no` |
| `USE_CAISI_LOGO` | Show CAISI logo in program management. | `true` or `false` | `true` |
| `COMMUNITY_ISSUE_CODETYPE` | Coding system for issues shared across facilities. | Text or code; see purpose | `icd10` |
| `VMSTAT_LOGGING_PERIOD` | VM statistics log interval in milliseconds. | Integer | `900000` |
| `WCB_FORM_REQUIRED_CODES` | WCB billing codes that require a form. | Comma-separated values or text | `19937,19938,19939,19940,19941,19943,19944,19167,19173,19174,19175,19134,19135` |
| `AdtA09Handler.CHECK_IN_LATE_ALLOWANCE` | Kiosk late check-in allowance in hours. | Integer | `2` |
| `AdtA09Handler.CHECK_IN_EARLY_ALLOWANCE` | Kiosk early check-in allowance in hours. | Integer | `4` |
| `ECHART_SIGN_LINE` | Signed encounter note template. | Text or code; see purpose | Bundled value; [see source](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/resources/carlos.properties) |
| `ECHART_VERSIGN_LINE` | Verified and signed note template. | Text or code; see purpose | Bundled value; [see source](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/resources/carlos.properties) |
| `QR_CODE_ERROR_CORRECTION_LEVEL` | QR error correction strength. | `L`, `M`, `Q`, or `H` | `H` |
| `QR_CODE_ENABLED_PROVIDER_DEFAULT` | Default QR setting for providers. | `true` or `false` | `false` |
| `QR_CODE_IMAGE_SCALE_FACTOR` | QR image scale. | Integer | `2` |
| `HELP_SEARCH_URL` | Help search URL with &#96;%s&#96; placeholder. | URL | Legacy external search address omitted. Review the target before enabling help links. |
| `multioffice.formalize.provider.id` | Validate provider IDs in multi-office mode. | `true` or `false` | `false` |
| `multioffice.formalize.doctor.minimum.provider.id` | Minimum permitted doctor provider ID. | Integer | `1` |
| `multioffice.formalize.doctor.maximum.provider.id` | Maximum permitted doctor provider ID. | Integer | `100` |
| `multioffice.admin.role.name` | Admin role name in multi-office mode. | Text or code; see purpose | `admin` |

### Email, prescribing, and consultations

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `DATE_FORMAT` | Date display format. | Java date format pattern | `yyyy-MM-dd` |
| `TIME_FORMAT` | Time display format. | Java time format pattern | `HH:mm:ss` |
| `IGNORE_PASSWORD_REQUIREMENTS` | Bypass password policy checks. | `true` or `false` | `false` |
| `ENABLE_CONFORMANCE_ONLY_FEATURES` | Enable features restricted to conformance testing. | `true` or `false` | `false` |
| `email.host` | SMTP host. | Text or code; see purpose | `localhost` |
| `email.port` | SMTP port. | Integer | `25` |
| `email.username` | SMTP user. | Optional text or path; see purpose | Empty string |
| `email.password` | SMTP password. | Optional text or path; see purpose | Empty; **set when SMTP authentication is used** |
| `email.protocol` | Mail protocol. | Mail protocol; bundled `smtp` | `smtp` |
| `email.connection_security` | Legacy mail security setting in the bundled file. | Text; bundled `ssl` | `ssl` |
| `email.smtp.auth` | Authenticate to SMTP. | `true` or `false` | `true` |
| `email.starttls.enable` | Use STARTTLS when available. | `true` or `false` | `true` |
| `ws_endpoint_url_base` | Base URL for web service endpoint. | URL | `https://127.0.0.1:8081/oscar` |
| `allowMultipleSameDayGroupAppt` | Allow multiple group appointments on one day. | `yes` or `no` | `yes` |
| `new_flowsheet_enabled` | Enable newer flowsheet view. | `true` or `false` | `true` |
| `rma_enabled` | Enable RMA module. | `true` or `false` | `false` |
| `workflow_enhance` | Enable enhanced workflow. | `true` or `false` | `true` |
| `indivica_hc_read_enabled` | Enable Indivica health-card reading. | `true` or `false` | `false` |
| `appt_formTbl` | Appointment form table override. | Table name or blank | Empty string |
| `AUTOCOMPLETE_RX_INSTRUCTIONS` | Suggest prescription instructions. | `true` or `false` | `true` |
| `rx_signature_enabled` | Allow electronic prescription signatures. | `true` or `false` | `true` |
| `rx_fax_enabled` | Enable prescription fax workflow. | `true` or `false` | `true` |
| `consultation_fax_enabled` | Enable consultation fax workflow. | `true` or `false` | `true` |
| `faxEnable` | Legacy fax enable flag. | `yes` or `no` | `no` |
| `printPDF_referring_prac` | Include referring practitioner on PDF. | `yes` or `no` | `no` |
| `consultation_signature_enabled` | Allow consultation signatures. | `true` or `false` | `true` |
| `CONSULTATION_APPOINTMENT_INSTRUCTIONS_LOOKUP` | Look up appointment instructions on consultations. | `true` or `false` | `true` |
| `CONSULTATION_PATIENT_WILL_BOOK` | Mark patient as booking consultation. | `true` or `false` | `false` |
| `CONSULTATION_LOCK_REFERRAL_DATE` | Prevent editing consultation referral date. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_ALLERGIES` | Include allergies in new consultation requests. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_MEDICATIONS` | Include medications in new consultation requests. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_PAST_MEDICAL_HISTORY` | Include past medical history in new consultation requests. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_SOCIAL_HISTORY` | Include social history in new consultation requests. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_FAMILY_HISTORY` | Include family history in new consultation requests. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_ONGOING_CONCERNS` | Include ongoing concerns in new consultation requests. | `true` or `false` | `false` |
| `CONSULTATION_AUTO_INCLUDE_REMINDERS` | Include reminders in new consultation requests. | `true` or `false` | `false` |
| `ENABLE_HEALTH_CARE_TEAM_IN_CONSULTATION_REQUESTS` | Add health-care-team details to consultation requests. | `true` or `false` | `false` |

### Ticklers, eForms, and imports

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `CPSO_SEARCH` | Enable CPSO practitioner search. | `true` or `false` | `true` |
| `tickler_warn_period` | Warning lead time for ticklers. | Integer | `1` |
| `eform_fax_enabled` | Allow faxing eForms. | `true` or `false` | `false` |
| `eform_signature_enabled` | Allow signatures on eForms. | `true` or `false` | `true` |
| `eform_generator_indivica_signature_enabled` | Indivica eForm generator signature option. | `true` or `false` | `true` |
| `eform_generator_indivica_print_enabled` | Indivica eForm generator print option. | `true` or `false` | `true` |
| `eform_generator_indivica_fax_enabled` | Indivica eForm generator fax option. | `true` or `false` | `true` |
| `seconds_till_considered_stale` | Seconds before cached data is considered stale; `-1` disables. | Integer | `-1` |
| `tickler_edit_enabled` | Allow editing ticklers. | `true` or `false` | `true` |
| `tickler_email_enabled` | Enable tickler email notifications. | `true` or `false` | `false` |
| `tickler_default_assigned_provider` | Default tickler assignee to current provider. | `true` or `false` | `false` |
| `tickler_email_provider_enabled` | Email provider about assigned ticklers. | `true` or `false` | `false` |
| `tickler_email_provider_from_address` | Sender address for provider tickler email. | Text or code; see purpose | `test@example.com` |
| `tickler_email_provider_subject` | Subject for provider tickler email. | Text or code; see purpose | `OSCAR Tickler received` |
| `tickler.default_sort_order` | Default tickler sort direction. | `asc` or `desc` | `asc` |
| `consultation_dynamic_labelling_enabled` | Enable dynamic consultation labels. | `true` or `false` | `true` |
| `resource_base_url` | Base URL for online resources. | URL | `https://github.com/carlos-emr/carlos/wiki` |
| `moh_file_management_enabled` | Enable Ministry of Health file management. | `true` or `false` | `false` |
| `ONEDT_INBOX` | Ontario EDT inbox directory. | Absolute path or route | `/var/lib/CarlosDocument/carlos/onEDTDocs/inbox/` |
| `ONEDT_OUTBOX` | Ontario EDT outbox directory. | Absolute path or route | `/var/lib/CarlosDocument/carlos/onEDTDocs/outbox/` |
| `ONEDT_SENT` | Ontario EDT sent directory. | Absolute path or route | `/var/lib/CarlosDocument/carlos/onEDTDocs/sent/` |
| `ONEDT_ARCHIVE` | Ontario EDT archive directory. | Absolute path or route | `/var/lib/CarlosDocument/carlos/onEDTDocs/archive/` |
| `onare_labreqver` | Ontario lab requisition version. | Code or identifier text | `10` |
| `prenatal_screening_eform_group` | eForm group for prenatal screening. | Text or code; see purpose | `IPS` |
| `prenatal_screening_name` | Prenatal screening display name. | Text or code; see purpose | `Integrated Prenatal Screening` |
| `prenatal_screening_abbrv` | Prenatal screening abbreviation. | Text or code; see purpose | `IPS` |
| `showRxChartNo` | Print chart number on prescriptions. | `true` or `false` | `false` |
| `web_service_client.connection_timeout_ms` | Outbound web service connection timeout. | Integer | `1500` |
| `web_service_client.received_timeout_ms` | Outbound web service receive timeout. | Integer | `3000` |
| `default_bill_center` | Default billing center when none is selected. | Optional text or path; see purpose | Empty string |
| `default_search_mode` | Default patient lookup mode on appointment and related screens. | `search_name` or `search_hin` on appointment search | `search_name` |
| `mrp_model` | Use most responsible provider model. | `yes` or `no` | `yes` |
| `appointment_locking_timeout` | Appointment lock timeout; `0` disables locking. | Integer | `0` |
| `prevention_show_comments` | Show comments in prevention list. | `true` or `false` | `false` |
| `form_intake_program_access_service_id` | Program-access intake service ID. | Integer | `10016` |
| `form_intake_program_access_fid` | Program-access intake form ID. | Integer | `1` |
| `form_intake_program_cash_service_id` | Cash intake service ID. | Integer | `10016` |
| `form_intake_program_cash_fid` | Cash intake form ID. | Integer | `1` |

### Documents, identity, and external services

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `warnOnDeleteBill` | Warn before deleting a bill. | `true` or `false` | `false` |
| `lab_req_include_chartno` | Print chart number on lab requisitions. | `true` or `false` | `true` |
| `use_lab_clientreference` | Put form ID in lab requisition client reference. | `true` or `false` | `true` |
| `useDemoClinicInfoOnInvoice` | Use current patient and clinic details on invoice. | `true` or `false` | `true` |
| `INVOICE_DIR` | Directory for saved invoice PDFs. | Absolute path or route | `/var/lib/CarlosDocument/carlos/billing/invoices` |
| `DEMOGRAPHIC_PATIENT_CLINIC_STATUS` | Show patient clinic status. | `true` or `false` | `true` |
| `DEMOGRAPHIC_PATIENT_ROSTERING` | Show patient rostering. | `true` or `false` | `true` |
| `DEMOGRAPHIC_WAITING_LIST` | Enable patient waiting list. | `true` or `false` | `true` |
| `health_tracker` | Show Health Tracker link in encounter measurements. | `true` or `false` | `true` |
| `INCOMINGDOCUMENT_DIR` | Incoming document queue root. | Absolute path or route | `/var/lib/CarlosDocument/carlos/incomingdocs` |
| `INCOMINGDOCUMENT_RECYCLEBIN` | Move deleted pages to recycle folders. | `true` or `false` | `true` |
| `ALLOW_UPDATE_DOCUMENT_CONTENT` | Allow editing assigned document content. | `true` or `false` | `true` |
| `displayNotesOnScheduleScreen` | Show notes on schedule. | `true` or `false` | `true` |
| `displayAlertsOnScheduleScreen` | Show alerts on schedule. | `true` or `false` | `true` |
| `mandatory_password_reset` | Require password reset on first login. | `true` or `false` | `true` |
| `TOMCAT_KEYSTORE_FILE` | IHE client keystore path. | Absolute path or route | `/home/oscar/ihe/ihe.keystore.jks`; verify for IHE integration |
| `TOMCAT_KEYSTORE_PASSWORD` | IHE client keystore password. | Text or code; see purpose | Bundled example; **set for IHE integration** |
| `TOMCAT_TRUSTSTORE_FILE` | IHE truststore path. | Absolute path or route | `/home/oscar/ihe/ihe.truststore.jks`; verify for IHE integration |
| `TOMCAT_TRUSTSTORE_PASSWORD` | IHE truststore password. | Text or code; see purpose | Bundled example; **set for IHE integration** |
| `mcedt.enabled` | Enable MCEDT integration. | `true` or `false` | `false` |
| `mcedt.logging.skip` | Skip MCEDT SOAP detail logging. | `true` or `false` | `false` |
| `mcedt.keystore.user` | MCEDT keystore alias or user. | Optional text or path; see purpose | Empty string |
| `mcedt.keystore.pass` | MCEDT keystore password. | Optional text or path; see purpose | Empty; **set when MCEDT is enabled** |
| `mcedt.service.user` | MCEDT service username. | Optional text or path; see purpose | Required when MCEDT is enabled; otherwise blank |
| `mcedt.service.pass` | MCEDT service password. | Optional text or path; see purpose | Required when MCEDT is enabled; otherwise blank |
| `mcedt.service.url` | MCEDT service endpoint. | Optional text or path; see purpose | Required when MCEDT is enabled; otherwise blank |
| `mcedt.service.conformanceKey` | MCEDT conformance key. | Optional text or path; see purpose | Required when MCEDT is enabled; otherwise blank |
| `mcedt.service.id` | MCEDT primary service ID. | Optional text or path; see purpose | Required when MCEDT is enabled; otherwise blank |
| `mcedt.service.designated.ids` | Comma-separated MCEDT designated service IDs. | Optional text or path; see purpose | Empty string |
| `mcedt.mailbox.enabled` | Enable automated MCEDT mailbox. | `true` or `false` | `true` |
| `mcedt.last.downloadedID.file` | MCEDT last-download marker file. | Text or code; see purpose | `.LastDownloadedID` |
| `mcedt.service.clientKeystore.properties` | External MCEDT client-keystore property file. | Absolute path or route | `/var/lib/mcedt/clientKeystore.properties` |
| `encrypted_xml.remove_cid_prefix` | Remove `cid:` prefix from encrypted XML attachments. | `true` or `false` | `true` |
| `showSexualHealthLabel` | Show sexual health label. | `true` or `false` | `false` |
| `hcv.type` | Health card validation mode. | `simple` or `online` | `simple` |
| `hcv.logging.skip` | Skip HCV SOAP details in logs. | `true` or `false` | `true` |
| `hcv.keystore.user` | Online HCV keystore alias. | Text or code; see purpose | Bundled example; **set service value for online HCV** |
| `hcv.keystore.pass` | Online HCV keystore password. | Text or code; see purpose | Bundled example; **set service value for online HCV** |
| `hcv.service.user` | Online HCV service username. | Text or code; see purpose | Bundled example; **set service value for online HCV** |
| `hcv.service.pass` | Online HCV service password. | Text or code; see purpose | Bundled example; **set service value for online HCV** |
| `hcv.service.url` | Online HCV endpoint. | URL | Bundled example; **set service value for online HCV** |
| `hcv.service.conformanceKey` | Online HCV conformance key. | Text or code; see purpose | Bundled example; **set service value for online HCV** |
| `hcv.service.id` | Online HCV service ID. | Code or identifier text | Bundled example; **set service value for online HCV** |
| `hcv.service.clientKeystore.properties` | External HCV client-keystore property file. | Absolute path or route | Bundled example; **set service value for online HCV** |
| `cobalt` | Enable experimental Cobalt UI. | `yes` or `no` | `no` |
| `invoice_reports.print.hide_name` | Hide patient name on printed invoice reports. | `true` or `false` | `false` |

### Clinical preferences and user interface

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `referral_menu` | Show specialist referral menu in schedule. | `yes` or `no` | `no` |
| `oscarMeasurements.orderGroupById` | Order measurement groups by ID rather than display name. | `true` or `false` | `false` |
| `ENCOUNTER_TIME_MANDATORY` | Require encounter time. | `true` or `false` | `false` |
| `search.searchName.addLeadingWildcard` | Prefix patient name search with wildcard. | `true` or `false` | `false` |
| `USE_NEW_PATIENT_CONSENT_MODULE` | Enable newer patient consent module. | `true` or `false` | `true` |
| `skip_postal_code_validation` | Skip patient postal-code validation. | `true` or `false` | `false` |
| `print.includeMRP` | Include MRP in printed reports. | `true` or `false` | `true` |
| `print.useCurrentProgramInfoInHeader` | Use current program details in print header. | `true` or `false` | `false` |
| `enable_rx_custom_methodone_suboxone` | Enable custom methadone/Suboxone prescription fields. | `true` or `false` | `false` |
| `enable_rx_watermark` | Add watermark to prescriptions. | `true` or `false` | `false` |
| `rx_strict_med_term` | Validate prescription medication term strictly. | `true` or `false` | `false` |
| `rx_select_long_term_when_repeat` | Select long-term when repeating prescription. | `true` or `false` | `false` |
| `rx.disable_allergy_warnings` | Suppress allergy warnings while prescribing. | `true` or `false` | `false` |
| `ENABLE_PREVENTION_BILLING` | Enable prevention billing. | `true` or `false` | `false` |
| `password.pastPasswordsToNotUse` | Number of previous passwords that cannot be reused. | Integer | `0` |
| `cvc.url` | Canadian Vaccine Catalogue URL. | HTTPS URL or blank | Empty string |
| `referral_no.msg` | Validation message for referral number. | Text or code; see purpose | `Must be an integer` |
| `referral_no.pattern` | Validation regex for referral number. | Text or code; see purpose | `^[a-zA-Z0-9]*$` |
| `hide_ConReport_link` | Hide ConReport navigation link. | `true` or `false` | `true` |
| `hide_eConsult_link` | Hide eConsult navigation link. | `true` or `false` | `true` |
| `ocean_host` | Ocean service host. | URL | `https://ocean.cognisantmd.com` |
| `log.purge.minDays` | Minimum age in days for log purge. | Integer | `7` |
| `log.purge.mysqldump` | Path to `mysqldump` for purge process. | Absolute path or route | `/usr/bin/mysqldump` |
| `default_phu` | Default public health unit code. | Code or identifier text | `20` |
| `encounter.remove_empty_tmp_notes` | Avoid saving empty temporary encounter notes. | `yes` or `no` | `no` |
| `consultation_display_practitioner_no` | Show practitioner number on consultation PDF. | `true` or `false` | `false` |
| `dhir.enabled` | Enable Digital Health Immunization Repository. | `true` or `false` | `false` |
| `inbox.labels.sticky` | Carry lab labels to newer versions of the same lab. | `true` or `false` | `false` |
| `SHOW_INDICATOR_DASHBOARD_NUMBERS` | Show raw counts instead of percentages on indicator dashboard. | `true` or `false` | `true` |
| `SHOW_PREVENTION_STOP_SIGNS` | Show prevention warning signs on schedule. | `true` or `false` | `false` |
| `phu.hide` | Hide public health unit on master record. | `true` or `false` | `true` |
| `NEW_CONTACTS_UI` | Enable newer contacts view. | `true` or `false` | `true` |
| `NEW_CONTACTS_UI_EXTERNAL_CONTACT` | Show external contacts in newer contacts view. | `true` or `false` | `true` |
| `DEMOGRAPHIC_PATIENT_HEALTH_CARE_TEAM` | Show patient health-care team on demographics. | `true` or `false` | `true` |
| `iso3166.2.enabled` | Use province and country dropdowns. | `true` or `false` | `true` |
| `appointment.paste.status` | Copy appointment status when pasting. | `true` or `false` | `false` |
| `appointment.paste.location` | Copy appointment location when pasting. | `true` or `false` | `false` |
| `schedule.hideNonScheduledDaysInWeekView` | Hide unscheduled days in week view. | `true` or `false` | `false` |
| `newui.enabled` | Enable newer UI. | `true` or `false` | `false` |
| `ENABLE_SECURITY_OBJECT_DEBUG` | Show security-object names in the UI for debugging. | `true` or `false` | `false` |

### MFA and web protection

| Key | Purpose | Valid values or format | Bundled default if no override |
| --- | --- | --- | --- |
| `mfa.enabled` | Require multi-factor authentication. | `true` or `false` | `true` |
| `mfa.registration.qrcode.provider.name` | Issuer name shown in MFA authenticator app. | Text shown by authenticator apps | `CARLOS EMR` |
| `mfa.legacy.pin.enable` | Allow legacy MFA PIN flow. | `true` or `false` | `true` |
| `TARGET_SLOT_ORDINAL` | Open-slot number targeted by next-available search. | Positive integer (≥1); invalid values use 3 | `3` |
| `WAF_RATE_LIMIT_ENABLED` | Enable request rate limits. | `true` or `false` | `true` |
| `WAF_RATE_LIMIT_MODE` | Log only or return HTTP 429. | `detect` or `enforce` | `enforce` |
| `WAF_RATE_LIMIT_DEFAULT_REQUESTS` | Default requests per window. | Integer | `3000` |
| `WAF_RATE_LIMIT_DEFAULT_WINDOW_SECONDS` | Default window length. | Integer | `60` |
| `WAF_RATE_LIMIT_PATHS` | Path-specific request limits. | Comma-separated `path=requests/windowSeconds` rules | `/login=30/60,/mfa/=30/60,/forcepasswordreset=10/60,/forcepasswordresetSubmit=10/60,/ws/LoginService=30/60,/ws/oauth/=60/60,/lab/CMLlabUpload=30/60,/lab/newLabUpload=30/60,/ws/rs/soapTokens=30/60,/ws/=1200/60` |
| `WAF_RATE_LIMIT_EXEMPT_IPS` | IP addresses exempt from rate limits. | Comma-separated IP addresses | `127.0.0.1,::1,0:0:0:0:0:0:0:1` |
| `WAF_RATE_LIMIT_CLEANUP_INTERVAL_SECONDS` | Stale counter cleanup cadence. | Integer | `300` |
| `WAF_RATE_LIMIT_MAX_COUNTERS` | Maximum retained rate-limit counters. | Integer | `50000` |
| `response.sanitization.enabled` | Replace stack traces in HTTP error responses. | `true` or `false` | `true` |

### Additional beta 11 defaults

| Key | Purpose | Format | Bundled default |
| --- | --- | --- | --- |
| `AbandonOldChart` | Persist modern chart writes in the current store. Required across rollback. | `true` | `true` |
| `ENABLE_EDIT_APPT_STATUS` | Use configured statuses and show Appointment Status Setting. A blank key also enables the list. | `yes` or `no` | `yes` |
| `db_reporting_username` | Separate read-only Query by Example database user. | Site account | Empty string |
| `db_reporting_password` | Password for the reporting user. | Protected site credential | Empty string |
| `invoice_due_date` | Due date interval on Ontario third-party invoices. | Days | `30` |
| `privateConsentEnabled` | Private consent option. | `true` or `false` | `true` |
| `WAF_RATE_LIMIT_INDEPENDENT_PATHS` | Paths with a separate counter. | Comma-separated paths | `/ws/rs/soapTokens` |
| `WAF_RATE_LIMIT_IPV6_PREFIX_LENGTH` | IPv6 network size for request counters. | Prefix length | `64` |
| `soap.auth.allow.second.factor.accounts` | Compatibility setting for accounts with a second factor. Review the SOAP authentication policy before changing. | `true` or `false` | `false` |
| `oauth.scope.enforcement.enabled` | Apply OAuth scope checks. | `true` or `false` | `false` |
| `oauth.scope.legacy.access` | Access policy for legacy clients. | See OAuth configuration contract | `restricted` |

## Opt-in settings

These keys are present only as commented examples in the bundled file, or are documented next to related settings. An absent key stays **unset** unless a fallback is stated below. A commented example is not itself a default. Set integration keys together and check the relevant service guide before turning a feature on.

| Key | Purpose | Valid values or format | If not set |
| --- | --- | --- | --- |
| `casemgmt.note_lock_timeout_minutes` | Idle note edit lock, in minutes (2–1440). | Minutes | 5 |
| `eform.pdf_import.enabled` | Local PDF import in the Visual eForm Editor. | `true` or `false` | true |
| `encounter.render_markdown` | Optional encounter formatting. | `true` or `false` | false |
| `soap.endpoints.disabled` | SOAP endpoint names to disable. | Comma-separated names | No list |
| `configured_report.max_csv_mb` | Configured reports limit for max csv mb. | Positive integer | 5 |
| `configured_report.max_identifier_rows` | Configured reports limit for max identifier rows. | Positive integer | 100000 |
| `configured_report.max_output_chars` | Configured reports limit for max output chars. | Positive integer | 5242880 |
| `configured_report.max_rows` | Configured reports limit for max rows. | Positive integer | 10000 |
| `configured_report.timeout_seconds` | Configured reports limit for timeout seconds. | Positive integer | 30 |
| `report_by_template.max_cell_chars` | Report by Template limit for max cell chars. | Positive integer | 65536 |
| `report_by_template.max_columns` | Report by Template limit for max columns. | Positive integer | 256 |
| `report_by_template.max_csv_mb` | Report by Template limit for max csv mb. | Positive integer | 5 |
| `report_by_template.max_html_mb` | Report by Template limit for max html mb. | Positive integer | 10 |
| `report_by_template.max_rows` | Report by Template limit for max rows. | Positive integer | 10000 |
| `report_by_template.timeout_seconds` | Report by Template limit for timeout seconds. | Positive integer | 30 |
| `showRxHin` | Show patient HIN on prescription. | `true` or `false` | Unset (no bundled value) |
| `RX_FOOTER` | Custom footer text on prescriptions. | Optional text or path; see purpose | Unset (no bundled value) |
| `HOME_DIR` | Filesystem directory for home. | Absolute path or route | Derived from `BASE_DOCUMENT_DIR` |
| `E2E_URL` | End-to-end export endpoint. | URL | Unset (no bundled value) |
| `E2E_DIFF` | Use differential rather than full export. | `on` or `off` | Unset; export mode set only if integration configured |
| `E2E_DIFF_DAYS` | Lookback days for differential export. | Integer | Unset (no bundled value) |
| `meditech_id` | Show Meditech ID in legacy IBD clinic flow. | `yes` or `no` | Unset (no bundled value) |
| `mc_number` | Show medical chart number in legacy IBD clinic flow. | `yes` or `no` | Unset (no bundled value) |
| `eform_in_appointment` | Show eForm link on appointments. | `yes` or `no` | Unset (no bundled value) |
| `billing_on_timezone` | Time zone for Ontario billing date conversion. | IANA time zone, such as `America/Toronto` | Server default time zone |
| `hctype` | Default health-card type on new demographic form. | Health-card type code, usually a province code | `billregion` value |
| `defaultsex` | Default sex on new demographic form. | `M` or `F` in the classic demographic form | Unset; user preference may supply one |
| `msp_error_codes` | File containing MSP error codes. | Text or code; see purpose | Unset (no bundled value) |
| `BC_DEFAULT_ALT_BILLING` | Enable default alternate BC billing. | `yes` or `no` | Unset (no bundled value) |
| `group_billing` | Enable group billing. | `on` or `off` | Unset (no bundled value) |
| `scheduleSiteID` | Site IDs used by scheduling. | Text or code; see purpose | Unset (no bundled value) |
| `EFORM_IMAGES_DIR` | Filesystem directory for eform images. | Absolute path or route | Derived from `BASE_DOCUMENT_DIR` |
| `eform_databaseap_config` | eForm database application config file. | Absolute path or route | Unset (no bundled value) |
| `form_record_path` | Stored form record directory. | Absolute path or route | Derived from `BASE_DOCUMENT_DIR` |
| `oscarcomm` | Enable oscarComm link for eligible users. | `on` or `off` | Unset (no bundled value) |
| `oscarMeasurement_css_upload_path` | Measurements stylesheet upload directory. | Absolute path or route | Unset (no bundled value) |
| `MEASUREMENT_DS_DIRECTORY` | External flowsheet DRL rule directory. | Absolute filesystem directory | Bundled classpath rules |
| `MEASUREMENT_DS_HTML_DIRECTORY` | External flowsheet HTML directory. | Absolute filesystem directory | Bundled classpath HTML |
| `PREVENTION_ITEMS` | Prevention items XML resource. | Text or code; see purpose | Bundled classpath resource |
| `PREVENTION_CONFIG_SETS` | Prevention configuration set list. | Optional text or path; see purpose | Unset (no bundled value) |
| `WORKFLOW_DS_DIRECTORY` | External workflow DRL rule directory. | Absolute filesystem directory | Bundled classpath rules |
| `ECT_AUTOSAVE_TIMER` | Encounter auto-save timer; `-1` disables. | Integer | Unset (no bundled value) |
| `ECT_SAVE_FEEDBACK_TIMER` | Encounter save feedback duration in milliseconds. | Integer | Unset (no bundled value) |
| `demographicExt` | Additional demographic fields. | Optional text or path; see purpose | Unset (no bundled value) |
| `default_schedule_viewall` | Show all provider schedules by default. | `true` or `false` | Unset (no bundled value) |
| `SHOW_APPT_REASON` | Show appointment reason in appointment view. | `yes` or `no` | Unset (no bundled value) |
| `encryption.util.secret.key` | Durable startup and data encryption key. Restore the original with the database. | Base64 AES, 16, 24 or 32 bytes after decoding | Generated only with a writable external file on a new deployment. |
| `fax.max_response_mb` | Maximum single fax-provider response in MiB. | Positive integer MiB | `512` MiB |
| `carlos_temp_purge_interval_ms` | Orphaned temporary file sweep interval. | Nonnegative integer milliseconds; `0` disables | `3600000` ms |
| `carlos_temp_purge_max_age_hours` | Minimum age of temporary files eligible for purge. | Positive integer hours | `24` hours |
| `province_names` | Province code and display-name pairs. | Text or code; see purpose | Unset (no bundled value) |
| `pathnet_url` | Pathnet DLL location. | Text or code; see purpose | Unset (no bundled value) |
| `pathnet_username` | Pathnet integration username. | Text or code; see purpose | Unset (no bundled value) |
| `pathnet_password` | Pathnet integration password. | Site secret or credential | Unset (no bundled value) |
| `CDM_ALERTS` | Chronic disease alert codes. | Comma-separated values or text | Unset (no bundled value) |
| `COUNSELING_CODES` | Codes used for counseling alerts. | Comma-separated values or text | Unset (no bundled value) |
| `ALERT_POLL_FREQUENCY` | Alert polling interval in milliseconds. | Integer | Unset (no bundled value) |
| `PATHNET_LABS` | Accept Pathnet labs. | `yes` or `no` | Unset (no bundled value) |
| `MDS_LABS` | Accept MDS labs. | `yes` or `no` | Unset (no bundled value) |
| `CML_LABS` | Accept CML labs. | `yes` or `no` | Unset (no bundled value) |
| `Epsilon_LABS` | Accept Epsilon labs. | `yes` or `no` | Unset (no bundled value) |
| `LAB_TYPES` | Enabled lab type list. | Optional text or path; see purpose | Unset (no bundled value) |
| `confirmAck` | Require confirmation before filing acknowledged inbox documents. | `yes` or `no` | Unset (no bundled value) |
| `maxTmpSave` | Limit temporary encounter notes to recent two weeks. | `on` or `off` | Unset (no bundled value) |
| `REDIRECT_TRACKING_DATA_RETENTION_MILLIS` | How long to retain redirect tracking records. | Integer | `-1` (no culling) |
| `multisites` | Enable multi-site support. | `on` or `off` | Unset (no bundled value) |
| `email.recipient_override` | Send all mail to a test recipient. | Text or code; see purpose | Unset (no bundled value) |
| `email.print_instead_of_send` | Log/print email instead of sending it. | `true` or `false` | Unset (no bundled value) |
| `appt_status_here` | Appointment status code for arrival. | Text or code; see purpose | Unset (no bundled value) |
| `quick_chart_size` | Number of entries in quick chart. | Integer | Unset (no bundled value) |
| `tickler_email_from_address` | Sender address for tickler email. | Text or code; see purpose | Unset (no bundled value) |
| `tickler_email_subject` | Subject for tickler email. | Text or code; see purpose | Unset (no bundled value) |
| `lab_req_override` | Override lab requisition details. | `true` or `false` | Unset (no bundled value) |
| `lab_req_provider` | Provider name on lab requisition. | Text or code; see purpose | Unset (no bundled value) |
| `lab_req_billing_no` | Billing number on lab requisition. | Code or identifier text | Unset (no bundled value) |
| `pdfLabelApptProvider` | PDF label template for appointment provider. | Absolute path or route | Unset (no bundled value) |
| `pdfLabelMRP` | PDF label template for MRP. | Absolute path or route | Unset (no bundled value) |
| `fax_clinic_id` | Clinic ID in temporary fax filenames. | Text or code; see purpose | Unset (no bundled value) |
| `fax_file_location` | Directory for outgoing fax files. | Optional text or path; see purpose | Unset (no bundled value) |
| `clinic_billing_phone` | Billing office phone number. | Optional text or path; see purpose | Unset (no bundled value) |
| `decision_support_dir` | Directory for additional billing rules. | Optional text or path; see purpose | Unset (no bundled value) |
| `decision_support_files` | Billing rule XML file names. | Optional text or path; see purpose | Unset (no bundled value) |
| `encounter.hide_invoices` | Hide one-line invoice notes in encounter. | `true` or `false` | Unset (no bundled value) |
| `privateConsentPrograms` | Program IDs subject to private consent. | Comma-separated values or text | Unset (no bundled value) |
| `program_domain.show_echart` | Show eChart across program domain. | `true` or `false` | Unset (no bundled value) |
| `odb_formulary_file` | Override Ontario Drug Benefit formulary file. | Optional text or path; see purpose | Unset (no bundled value) |
| `prescript.drugofchoice.hide` | Hide drug-of-choice button in prescription view. | `true` or `false` | Unset (no bundled value) |
| `ONTARIO_MD_INCOMINGREQUESTOR` | Enable OntarioMD incoming requestor. | `yes` or `no` | Unset (no bundled value) |
| `rx_watermark_file_name` | Prescription watermark image filename. | Text or code; see purpose | Unset (no bundled value) |
| `showPrimaryCarePhysicianCheck` | Show primary care physician checkbox. | `yes` or `no` | Unset (no bundled value) |
| `showEmploymentStatus` | Show employment status field. | `yes` or `no` | Unset (no bundled value) |
| `carlosBaseUrl` | Public base URL required for eConsult SSO. | Public `https://host[:port]` URL | Required for eConsult SSO; otherwise unset |
| `cme_js` | Ocean toolbar switch. | `ocean` to enable Ocean toolbar; unset disables it | Unset; Ocean toolbar disabled |
| `dhir.timeout` | DHIR timeout. | Integer | Unset (no bundled value) |
| `dhir.url` | DHIR service URL. | Optional text or path; see purpose | Unset (no bundled value) |
| `lab_req_eform_group` | eForm group linked from lab results. | Optional text or path; see purpose | Unset (no bundled value) |
| `show_aua` | Show acceptable use agreement on login. | `always` to show the agreement; unset hides it | Unset; agreement hidden |
| `DISPLAY_ERROR` | Show developer error details; use only with synthetic data in isolated development. | `true` or `false`; only enable in an isolated test environment | `false` (developer details hidden) |

## Other supported overrides

Some current features read keys that the bundled template does not declare. Add these only for the named feature; their defaults come from application code or the package setup. The [browser renderer guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/eform-browser-pdf-renderer.md) and [fax provider guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/fax-provider-configuration-and-ux.md) have the full service requirements.

| Key | Purpose | Valid values or format | If not set |
| --- | --- | --- | --- |
| `eform_pdf_browser_base_url` | Loopback URL opened by the PDF renderer. | Loopback HTTP URL for this CARLOS context | Derived from the request or `project_home`. |
| `eform_pdf_browser_chromium_path` | Chromium executable for the renderer. | Absolute executable path | Unset; browser discovery uses the system installation. |
| `eform_pdf_browser_service_url` | Already running browser driver endpoint. | Loopback HTTP URL with explicit port; optional path token | `http://127.0.0.1:9515`; the Debian package writes its own endpoint and token. |
| `eform_pdf_browser_startup_check` | Renderer availability probe at startup. | `warn`, `required` (legacy alias for warn), or `off` | `warn`. |
| `eform_pdf_browser_strict_network_gate` | Treat off-origin/failed resources and severe script errors as render failures. | `true` or `false` | `false`. |
| `eform_pdf_browser_saved_view_profile_enabled` | Saved-view dependency profile and renderer APCache bridge. | `true` or `false` | `true`. |
| `srfax.api.url` | Direct SRFax API endpoint. | HTTPS URL on `srfax.com` or a subdomain | `https://www.srfax.com/SRF_SecWebSvc.php`. |
| `ENABLE_ACCOUNT_LOCKING` | Enable account lockout checks. | `true`, `yes`, or `on` to enable; other values disable | Disabled. |

## Change and verify

On the CARLOS server, edit `/etc/carlos-emr/carlos.properties` as an administrator, then run `sudo carlos-ctl restart` and `sudo carlos-ctl check`. Check the affected workflow or integration as well; `check` does not exercise every setting. Keep secrets out of command history, tickets, and screenshots. Preserve a protected copy of `encryption.util.secret.key` with the backup material. On another installation method, edit the configured override file and restart its Tomcat service.

[Server configuration reference](Server-configuration-reference) · [Integrations and services](Integrations-and-services) · [Backups and recovery](Backups-and-recovery)
