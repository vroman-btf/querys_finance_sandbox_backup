-- HI! THIS IS MY FIRST QUERY ON THIS REPOSITORY, C:

SELECT * EXCEPT (
  value_fx_accounting,
  value_usd_accounting,
  value_fx_bdg,
  version,
  subversion,
  payment_date
)
FROM `btf-finance-sandbox.Expenses.Cubo_Financiero`
WHERE mgmt_account_classification = 'P&L'
  AND version = 'REAL'
  AND subversion = 'REAL'
  AND mgmt_account_subclasification = 'SG&A'
  AND year >= 2025
  --AND service_country IN ('HQ', 'CL', 'MX', 'ES', 'US')
  AND source NOT LIKE '%Pe%'
  AND source NOT LIKE '%Ec%'
  AND source NOT LIKE '%Ar%'
  AND source NOT LIKE '%Seu%'
  AND source NOT LIKE '%Xerp%'
  AND source NOT LIKE '%Minu%'
  AND source NOT LIKE '%Col%'
  AND source NOT LIKE '%Br%'
  AND UPPER(TRIM(COALESCE(management_account_name, ''))) NOT IN (
    'PAYROLL',
    'SEVERANCE',
    'UNCOLLECTIBLE ACCOUNTS'
  );
