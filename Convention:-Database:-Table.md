# Table Name
The naming convention for table name should be prefixed start from `a_` to `z_`.
- The `a_` prefix means table top priority of data hierarchy.
- The `b_` to `z_` has lower priority of data hierarchy.

## Example
- The company data is mandatory, so in data hierarchy the `company table` will be have `a_` prefix.
- The sales order data that depends on another data, like user and product data. So, the `sales order` table should be have `d_` prefix.

![image](https://user-images.githubusercontent.com/90173920/178407111-d56c3380-4525-4633-96de-ef6ed4bcfb2a.png)


Back to [Convention: Database ](https://github.com/cenahcoid/product_knowledge/wiki/Convention:-Database).


 