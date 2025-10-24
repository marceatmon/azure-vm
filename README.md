<p align="center">
<img src="https://github.com/marceatmon/azure-files/blob/main/microsoft-azure.jpg" alt="Azure logo"/>
</p>

<h1>Microsoft Azure - Virtual Machine Installation</h1>
This tutorial outlines the creation and deployment of a Virtual Machine within Microsoft Azure.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)

<h2>Operating Systems Used </h2>

- Windows 11</b> (21H2)

<h2>List of Prerequisites</h2>

- Create a Resource Group (RG) in Microsoft Azure

<h2>Installation Steps</h2>

![image URL](https://github.com/marceatmon/azure-files/blob/main/VM%20Search.jpg)
</p>
<p>
From the Microsoft Azure homepage, click in the search bar and type "virtual machine." In the list of results, click Virtual Machines. Any previously created Virtual Machine (VM) will be listed here.
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Click%20Create.jpg)
</p>
<p>
Click on Create to create a new VM.
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Create%20VM%201.jpg)
</p>
<p>
Choose the subscription that you will be creating the VM under. If you only have 1 subscription, it may already be listed. Choose the previously created Resource Group (RG) and create a Virtual machine name and choose a region.
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Create%20VM%202.jpg)
</p>
<p>
Choose an Availability zone. If there is an issue with the zone, it will recommend another zone. In the Image section, choose the Operating System you are using. Also choose a size that has at least 2vcpus and 8GiB memory. 
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Create%20VM%204.jpg)
</p>
<p>
Choose a username and password. Then check the Licensing box at the bottom of the page and click Review + create.
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Create%20VM%206.jpg)
</p>
<p>
In the Virtual network section, click Create new and type a name of your choice in the box that appears on the right of the screen. Then click the Ok button at the bottom of the box and click Review + create.
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Create%20VM%207.jpg)
</p>
<p>
If all is well and the validation check has passed, click Create. If it has not passed the validation check, there will be changes that must be made. There may be recommendations made by Azure. Go back and make the required changes and click Create again.
</p>
<br />

![image URL](https://github.com/marceatmon/azure-files/blob/main/Final%20VM.jpg)
</p>
<p>
Once the VM has been created and deployed, a notification will appear. You can access the newly created VM by repeating the search for virtual machine. The new VM should be listed below along with the public IP address that will be used to login to the VM.
</p>
<br />


