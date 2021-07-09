# **Lab-1 : Storage account connectivity with blob and setting up SAS token.**


## **Step-1) Create an Azure storage account** 

To create a general-purpose v2 storage account in the Azure portal, follow these steps:
1.	In the Azure portal, select All services. In the list of resources, type Storage Accounts. As you begin typing, the list filters based on your 
        input. Select Storage Accounts.
2.	On the Storage Accounts window that appears, choose Add.
3.	Select the subscription in which to create the storage account.
4.	Under the Resource group field, select Create new. Enter a name for your new resource group, as shown in the following image.
5.	Next, enter a name for your storage account. The name you choose must be unique across Azure. The name also must be between 3 and 24 characters in length, and can include numbers and lowercase letters only.
6.	Select a location for your storage account, or use the default location.

Leave these fields set to their default values:


![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/1.png)

8. Select Review + Create to review your storage account settings and create the account.
9. Select Create.

This is how a storage account should look like :

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.png) <br /> <br />









## **Step 2) We have successfully created our storage account. Let us now configure the blob service. Go to your storage account, and click on Blobs.**

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/3.png)


Click on the container, to create a new container. First, enter the name of the container, this should be unique to all the containers that you will be creating in this particular account. We will choose the Blob access level for our demonstration. Finally, click on OK.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/4.png) <br /> <br />






## **Step-3) Generating a SAS Token using the Azure Portal**

1) To create a token via the Azure portal, first, navigate to the storage account you’d like to access under the Settings section then click Shared access signature. You can see an example of what this might look like below.

Leave all of the default checkboxes and click the Generate SAS and connection string button as shown below.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/5.png)



Once the token is generated, you will see it listed in the boxes below the Generate SAS and connection string button as shown below.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/6.png)



