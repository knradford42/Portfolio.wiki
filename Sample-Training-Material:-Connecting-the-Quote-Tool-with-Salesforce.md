## Connecting the Quote Tool with Salesforce

To begin, establish local access to the Management Portal and Quoting Tool.
```
yarn api
yarn portal
yarn quoting
```

This enables Management Portal and Quoting Tool websites on localhost:4200 and localhost:4202 respectively.

After sites are running, import data from SalesForce.
* Navigate to the Management Portal
* Click on SalesForce Import
* Click on each menu item and import all available data
* For Accounts, Import all the way to 01/2018 to receive the “Burger King” account.

Once all pertinent data is available, go to PSQL Marketplace. In Marketplace:
* Check to ensure the “Test Agent” partner is in your local database:
```
select * from partners where name = 'Test Agent';
```
* Pull the information needed from your user account:
```
select id, name from sf_users where name like (your name);
```
* Use the id field from your name to update the “admin” user with your SalesForce id:
```
update users set salesforce_id=(your salesforce id) where id=1;
```
* Find the parent_id of Burger King:
```
select name, parent_id from sf_accounts where name = 'Burger King';
```
* Verify the parent of Burger King is Test Agent:
```
select name, parent_id from sf_accounts where id = (Burger King’s parent_id);
```