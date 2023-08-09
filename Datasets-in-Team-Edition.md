A Dataset is a preconfigured table, or query result that analytical team members can effectively and safely use with Editor or Viewer [roles](https://dbeaver.com/2023/03/24/roles-in-team-edition-manager-editor-viewer/) in Team Edition. 

Administrators, Developers, and Managers [create](https://dbeaver.com/2023/03/03/roles-in-team-edition-administrator-developer/) Datasets using existing tables for their non-technical colleagues so that they could conduct data analysis and create reports not going deep into database mechanisms.

_**Datasets are stored in the Resource Manager server -> Team workspace -> Project -> Datasets folder.**_

_CloudBeaver Team Edition_

By checking the Show Datasets button, Administrators, Developers, and Managers can open the Datasets folder in the panel on the right to make their work convenient.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/d82af89f-2a27-4593-9d3e-47cd44a1c967)

The Datasets will appear here in the right panel.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/6bf03b1e-e897-4bf7-9172-11be0c930420)

The first way to create a new Dataset is to unfold your database connection in the Database Navigator, access the existing table, open it in the main view, and use the Add Dataset button at the bottom.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/f14c9a25-5bfb-44f7-b58e-c3fd858b9298)


It will appear on the right after clicking the Add Dataset button and entering the new Dataset Name.
![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/32e79270-0594-4d2d-ac87-897bcc9e9e14)

Right-click your Dataset on the right and get the context menu with the following options: Open, Edit, Rename, Delete, and Refresh. When you choose Edit, the SELECT statement used for the Dataset creation appears in the main view. You can edit it by specifying additional clauses. Remember to click the Save Dataset button at the bottom. The Refresh option is useful when you want to get the latest changes from your colleagues who work in another Team Edition client.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/8c68f7ea-c0ab-4af3-83c2-f8f4341a0631)

Another way to create a Dataset is to run the query you need in the SQL Editor and use the Result tab as a base. It will appear on the right after clicking the Add Dataset button and entering the new Dataset Name.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/8c5c4e05-99ca-4e61-a9f0-5e08b6e68100)


_DBeaver Team Edition_

 There are also two ways for that. You can access your existing table in the Database Navigator, open it in the main view, right-click somewhere, and choose the Create Dataset option in the context menu. Please keep in mind that after entering the name and saving, you can access your Dataset in the Datasets folder in the Project Explorer view.
![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/a4984dad-b2c3-493c-a1a9-d240f8a8bcf5)

You can also create a new Dataset from the Result tab. Run the query you need, right-click somewhere in the Result view, and choose the Create Dataset option.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/708ab704-a55f-482c-acf5-58355982a0d2)

Dataset changes are immediately available to colleagues. If you delete a Dataset in CloudBeaver Team Edition, it will immediately disappear in DBeaver Team Edition. If you decide to delete a Dataset in DBeaver Team Edition, click Refresh in the Datasets view on the right.


This is how Datasets look for Editors and Viewers. These roles have access only to CloudBeaver Team Edition, and datasets are the only entities available to them. They can apply filters to the Dataset, switch to the graph view, export data, and more.

![image](https://github.com/dbeaver/cloudbeaver/assets/49681450/1a9b177c-0082-4e7a-99ed-300468f5438f)


