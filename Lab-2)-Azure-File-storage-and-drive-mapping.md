## Step 1:
## Creating Storage Account on Azure: For using Azure File, you can use a storage account that is already created or else you can create a new one. Let’s see how to create a new Storage account below.
1.	Go to portal.azure.com.
2.	In the Search bar, search for Storage accounts.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.1.png)


3.	Click on “Add” and then provide all the required details.

•	Choose Subscription.

•	Select Resource Group, if you haven’t created it yet, create a new one.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.2.png)


•	Under Instance details, provide Storage account name. This should be unique.

•	Select your location.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.2.png)

•	You can leave the other fields set to their default value.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.3.png)

4.	Choose Review + Create, to review the Storage Account settings and create the account.
5.	Once the Storage account is created, it will look like this.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.4.png)

## Step 2:
## After the Storage account is created, you will need to create a File Share.

1.	Go to the Storage account which you created, select File Shares.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.5.png)

2.	Click on “+File Share” to get started. Name the File Share and set a quota in GiB to limit the total size of the files on File Share. Click Create.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.6.png)

## Step 3:
## We had created a File Share in Step 2, now we will map the Azure File Share as a Network Drive on the system.

1.	To map Azure File Share as a Network Drive, you need to use PowerShell terminal and the below information.
Go to the FileShare already created and click on Connect

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.7.png)



2. Choose the drive letter you want to use (should not be in use already) and then copy the PowerShell command specified in the snippet below.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.8.png)



3. Run the copied command in the PowerShell.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.9.png)



4. Verify that the command runs successfully and below message is received.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.10.png)



5. You will find a Network Drive created in the system mapped Azure File Share which we created.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.11.png)



6. You can now save any file in your Network Drive, which will appear in the Azure File Share and on all the connected devices.

![](https://github.com/OT-TRAINING/AzureStorage/blob/main/storage/2.12.png)





