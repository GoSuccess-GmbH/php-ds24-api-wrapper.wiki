## Affiliate

### [Affiliation](../../blob/main/src/Models/Affiliate/Affiliation.php)

| Property | Type | Default value |
| :--- | :--- | :--- |
| `commission_rate` | float\|null | null |
| `commission_currency` | string\|null | null |
| `default_commission_rate` | float\|null | null |
| `default_commission_fix` | float\|null | null |
| `default_commission_currency` | string\|null | null |
| `commission_fix` | float\|null| null |
| `is_on_first_pmnt_only` | string\|null| null |
| `product_id` | int\|null | null |
| `product_is_active` | bool\|null | null |
| `approval_status` | ApprovalStatus\|null | null |
| `approval_status_msg` | string\|null | null |

### [Commission](../../blob/main/src/Models/Affiliate/Commission.php)

| Property | Type | Default value |
| :--- | :--- | :--- |
| `affiliations` | Affiliation[]\|null | null |
| `affiliate_id` | int\|null | null |
| `affiliate_name` | string\|null | null |

### [CommissionUpdateRequest](../../blob/main/src/Models/Affiliate/CommissionUpdateRequest.php)

| Property | Type | Default value |
| :--- | :--- | :--- |
| `affiliate_id` | int\|string\|null | null |
| `product_ids` | string\|array | all |
| `commission_rate` | float\|null | null |
| `commission_fix` | float\|null | null |
| `commission_currency` | string\|null | null |
| `approval_status` | ApprovalStatus\|null | null |

### [CommissionUpdateResponse](../../blob/main/src/Models/Affiliate/CommissionUpdateResponse.php)

| Property | Type | Default value |
| :--- | :--- | :--- |
| `modified` | bool\|null | null |
| `affiliate_id` | int\|null | null |
| `not_create_reasons` | array\|null | null |
| `created_product_ids` | int[]\|null | null |
| `modified_product_ids` | int[]\|null | null |
| `unmodified_product_ids` | int[]\|null | null |