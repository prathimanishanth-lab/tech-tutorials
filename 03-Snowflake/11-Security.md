# Snowflake Security and Governance

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Understand authentication, authorization and role-based access control (RBAC).
- Distinguish account roles, database roles, ownership and role hierarchies.
- Apply least-privilege grants to databases, schemas, tables and warehouses.
- Understand dynamic masking, row access policies and sensitive data classification.
- Explain SSO, MFA, service identities, network policies and private connectivity.
- Monitor access and design a governed loan analytics pipeline.

## 1. Security architecture

Snowflake provides platform-level controls, while customers configure identities, privileges, policies and governance.

```text
Users / BI tools / ETL services
              |
       Authentication
       (SSO, MFA, keys)
              |
          Active role
              |
       Object privileges
              |
     Row / masking policies
              |
     Snowflake data objects
              |
       Audit and monitoring
```

**Authentication** verifies identity. **Authorization** determines which actions an identity can perform.

## 2. Role-based access control (RBAC)

Snowflake grants privileges to roles; roles are assigned to users or other roles. An active role and its inherited privileges determine accessible objects and actions.

Typical privileges:

| Privilege | Purpose |
|---|---|
| `USAGE` | Access a warehouse, database or schema as appropriate |
| `SELECT` | Read table or view data |
| `INSERT`, `UPDATE`, `DELETE` | Modify table data |
| `CREATE TABLE`, `CREATE VIEW` | Create objects within a schema |
| `OPERATE` | Perform supported warehouse operations |
| `MONITOR` | Inspect supported usage or operational information |
| `OWNERSHIP` | Control an object, including grant management subject to rules |

A `SELECT` grant alone is generally insufficient: a role also needs `USAGE` on the containing database and schema, plus warehouse access to execute queries.

## 3. Account roles vs database roles

| Account role | Database role |
|---|---|
| Exists at account scope | Exists within one database |
| Can carry privileges across databases and warehouses | Groups privileges on objects in its database |
| Can be assigned to users | Is granted to an account role or another compatible database role |
| Example: `REPORT_READER` | Example: `LEARNING_DB.MART_READER` |

Database roles help package access for one database. Account roles can combine database roles with warehouse access.

## 4. Least-privilege design

For a loan analytics system:

```text
ETL service role
  - USAGE on ETL warehouse
  - USAGE on database and RAW schema
  - INSERT/UPDATE as required on RAW tables

Reporting role
  - USAGE on BI warehouse
  - USAGE on database and MART schema
  - SELECT on approved reporting views only
```

Avoid granting broad access to raw customer data merely because a user needs a Power BI report.

## 5. Practical role and grant example

> Sandbox example. Role creation and grants require suitable administrative privileges. Replace object names and grants according to your access model.

```sql
CREATE ROLE IF NOT EXISTS REPORT_READER;
CREATE ROLE IF NOT EXISTS ETL_WRITER;

GRANT USAGE ON DATABASE LEARNING_DB TO ROLE REPORT_READER;
GRANT USAGE ON SCHEMA LEARNING_DB.MART TO ROLE REPORT_READER;
GRANT SELECT ON ALL VIEWS IN SCHEMA LEARNING_DB.MART
  TO ROLE REPORT_READER;

GRANT USAGE ON DATABASE LEARNING_DB TO ROLE ETL_WRITER;
GRANT USAGE ON SCHEMA LEARNING_DB.RAW TO ROLE ETL_WRITER;
GRANT INSERT, UPDATE, DELETE, SELECT
  ON ALL TABLES IN SCHEMA LEARNING_DB.RAW
  TO ROLE ETL_WRITER;

-- Assign only the warehouse privileges each role needs.
-- GRANT USAGE ON WAREHOUSE BI_WH TO ROLE REPORT_READER;
-- GRANT USAGE ON WAREHOUSE ETL_WH TO ROLE ETL_WRITER;
```

`ON ALL` affects existing objects. To cover future objects, use appropriately scoped **future grants** and review grant precedence and managed-access schema behavior.

## 6. Inspecting privileges

```sql
SHOW GRANTS TO ROLE REPORT_READER;
SHOW GRANTS ON SCHEMA LEARNING_DB.MART;
SELECT CURRENT_ROLE(), CURRENT_SECONDARY_ROLES();
```

Use a test identity to verify both intended access and denied access. The ability to inspect grants depends on privileges.

## 7. Dynamic data masking

A **masking policy** controls the value returned from a protected column according to the execution context, often the active role or a role in the session hierarchy.

Example: reveal an email address only to an authorized role.

```sql
-- Requires privileges to create and apply policies.
CREATE OR REPLACE MASKING POLICY LEARNING_DB.MART.EMAIL_MASK
AS (VAL STRING) RETURNS STRING ->
  CASE
    WHEN IS_ROLE_IN_SESSION('PII_READER') THEN VAL
    ELSE '***MASKED***'
  END;

-- Example application, assuming a matching column exists:
-- ALTER TABLE LEARNING_DB.MART.CUSTOMERS
--   MODIFY COLUMN EMAIL SET MASKING POLICY LEARNING_DB.MART.EMAIL_MASK;
```

**Important:** Masking is not encryption or a replacement for RBAC. Test policy behavior with actual role hierarchies and reporting connections. Policy creation, ownership and application require appropriate privileges.

## 8. Row access policies

A **row access policy** controls which rows are visible based on policy logic. It is useful for region- or business-unit-based access.

```sql
-- Illustrative policy: only authorized roles see all regions.
CREATE OR REPLACE ROW ACCESS POLICY LEARNING_DB.MART.REGION_POLICY
AS (REGION STRING) RETURNS BOOLEAN ->
  IS_ROLE_IN_SESSION('GLOBAL_REPORT_READER')
  OR REGION = 'AU';

-- Example application, assuming REGION exists:
-- ALTER TABLE LEARNING_DB.MART.LOANS
--   ADD ROW ACCESS POLICY LEARNING_DB.MART.REGION_POLICY ON (REGION);
```

This sample intentionally permits Australian rows for other roles that already have object access. A real tenant-specific policy should map authorized roles or identities to permitted regions rather than hard-code a universal rule.

## 9. Secure views and governed reporting

Secure views can reduce exposure of underlying definitions and certain information, but they do not automatically grant access or mask all sensitive values.

```sql
CREATE OR REPLACE SECURE VIEW LEARNING_DB.MART.LOAN_PUBLIC_SUMMARY AS
SELECT CUSTOMER_ID, COUNT(*) AS LOAN_COUNT,
       SUM(AMOUNT) AS TOTAL_AMOUNT
FROM LEARNING_DB.RAW.LOANS
GROUP BY CUSTOMER_ID;
```

For public or broadly shared reporting, evaluate whether `CUSTOMER_ID` is itself identifying. Prefer aggregated, de-identified outputs when detailed identifiers are unnecessary.

## 10. Authentication and identity integration

Common patterns include:

- **SSO:** Federated sign-in through an identity provider such as Microsoft Entra ID.
- **MFA:** Additional authentication factors for interactive access.
- **SCIM:** Automated identity and group provisioning where configured.
- **Key-pair or OAuth authentication:** Common non-password approaches for supported service integrations.
- **Workload identity federation:** An option for supported service-to-service configurations.

Use current Snowflake-supported authentication methods and follow organizational security policy. Avoid shared human accounts and hard-coded passwords.

## 11. Securing service accounts

For ADF or another ETL integration:

1. Create a dedicated service identity with a documented owner.
2. Prefer supported short-lived or key-based authentication over embedded passwords.
3. Grant only the needed database, schema, table and warehouse privileges.
4. Store secrets and keys in a managed vault, not Git or pipeline YAML.
5. Rotate credentials or keys and monitor usage.
6. Restrict network access where appropriate.
7. Separate development, test and production identities.
8. Audit authentication failures and unexpected access.

## 12. Network controls and private connectivity

Snowflake supports network access controls and private connectivity options, subject to cloud provider, edition and configuration.

- **Network policies/rules:** Restrict supported inbound access by network criteria.
- **Private connectivity:** Use supported private endpoint patterns to reduce exposure to public network paths.
- **TLS:** Protects data in transit.
- **Encryption at rest:** Snowflake manages platform encryption, with additional key-management options depending on service features.

Test access carefully before enforcing restrictive network policies so that administrators and service pipelines are not locked out.

## 13. Data governance capabilities

| Capability | Purpose |
|---|---|
| Object tags | Classify and organize data assets |
| Sensitive data classification | Identify likely sensitive columns |
| Masking policies | Control returned column values |
| Row access policies | Filter visible rows |
| Access history | Investigate object access patterns |
| Query history | Review executed SQL and operational activity |
| Data lineage | Understand upstream/downstream relationships where available |
| Retention policies | Support recovery and data lifecycle decisions |

Governance also requires documented ownership, classification rules, review processes and retention obligations.

## 14. Monitoring and audit

```sql
-- Requires appropriate access; ACCOUNT_USAGE can be delayed.
SELECT QUERY_ID, USER_NAME, ROLE_NAME, QUERY_TEXT, START_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('DAY', -1, CURRENT_TIMESTAMP())
ORDER BY START_TIME DESC
LIMIT 50;
```

Review relevant login history, access history, grants and administrative changes through authorized views and tooling. Avoid broadly distributing raw audit logs because query text can contain sensitive information.

## 15. Real-world scenario: loan reporting with restricted PII

```text
SQL Server -> ADF -> Snowflake RAW (restricted)
                            |
                       ETL_WRITER
                            |
                    Curated MART views
                            |
               Masking / row access policies
                            |
                       REPORT_READER
                            |
                          Power BI
```

**Design:** ETL service identities can load approved raw data. BI readers access curated views only. Sensitive fields are excluded or masked, and row access is restricted by approved business rules. Audit access and validate the report under actual user roles.

## 16. Troubleshooting

| Symptom | Possible cause | Next step |
|---|---|---|
| `Object does not exist or not authorized` | Missing `USAGE`/`SELECT` or wrong context | Check active role, object path and grants |
| User sees masked values | Role not allowed by policy | Test session role and policy conditions |
| Too many rows visible | Row policy not applied or overly broad rule | Review policy attachment and identity mapping |
| ETL authentication fails | Expired key/token or integration configuration | Inspect authentication logs and credential lifecycle |
| BI cannot query | Missing warehouse `USAGE` | Check role and warehouse grants |
| Access changed unexpectedly | Ownership/grant changes or future grants | Audit grant history and deployment changes |

## 17. Knowledge check: questions and answers

1. **What is RBAC?** Granting privileges to roles rather than managing every permission directly per user.
2. **What is least privilege?** Providing only the access needed for a task.
3. **Account role vs database role?** Account roles operate across account resources; database roles package privileges within a database.
4. **What does `USAGE` do?** Enables access to supported objects such as databases, schemas and warehouses.
5. **Why is `SELECT` alone insufficient?** Database/schema access and query compute privileges may also be needed.
6. **What is a masking policy?** A rule controlling returned column values by context.
7. **What is a row access policy?** A rule controlling which rows a query can see.
8. **Does a secure view replace RBAC?** No.
9. **What is SSO?** Federated authentication through an identity provider.
10. **What is SCIM?** A standard for automated identity provisioning.
11. **How do you secure a service account?** Dedicated identity, least privilege, safe authentication, rotation and monitoring.
12. **What is a network policy?** A control restricting supported network access.
13. **What are tags used for?** Classifying and organizing data assets.
14. **How do you verify grants?** `SHOW GRANTS` and role-based access tests.
15. **How do you audit usage?** Query/access/login history and authorized monitoring tools.

## 18. Hands-on exercises

- [ ] Design `ETL_WRITER` and `REPORT_READER` privileges.
- [ ] Create sandbox roles and grant database/schema access.
- [ ] Verify that BI readers cannot query raw sensitive tables.
- [ ] Create a sample masking policy and test with two roles.
- [ ] Design a region-based row access policy.
- [ ] Document authentication for an ADF service identity.
- [ ] Identify which audit views would support an access investigation.
- [ ] Review the implications of future grants and object ownership.

## 19. Key takeaways

- Security starts with identity, RBAC and least privilege.
- Account and database roles help organize privileges at different scopes.
- Masking and row access policies provide additional data-level controls.
- Secure service identities and network controls reduce exposure.
- Governance requires classification, auditing, ownership and regular validation.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

