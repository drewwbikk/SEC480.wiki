## Windows 10

Follow the steps outlined [here](https://github.com/drewwbikk/SEC480/wiki/ISOs#windows-10) to download and create a Windows 10 iso. 

Then, a VM must be created so Windows can be installed to a virtual hard disk (vmdk file).

Here are the steps for VirtualBox:

Create a new Virtual Machine, input the name, and select the OS Type and Version. 

![Win10VMCreation](https://user-images.githubusercontent.com/70914096/178395452-6cee1141-4083-4127-9861-74afc60c153a.png)

Make sure Create a virtual hard disk now is selected. Click Create and it will open the prompt to create the virtual disk. Ensure VMDK is selected.

![Win10VMCreation2](https://user-images.githubusercontent.com/70914096/178395537-c49b2ca2-aca8-404a-a35d-f50bab5327c0.png)

Once then VM is created, attach the Windows 10 ISO you created earlier in the Settings of the VM -> Storage. Attach the ISO to the DVD drive. 

![Win10VMCreation3](https://user-images.githubusercontent.com/70914096/178395581-a6811033-be12-466d-825e-61d39dcbd903.png)

Start up the VM and install Windows. Shut down the VM once completed.

Next, to get the file paths enumerated, you can use a tool like FTK Imager. 

In FTK Imager, select File -> Add Evidence Item. Select an Image File and click Next. Then, provide the path to your VMDK (this is located in the VirtualBox VMs directory in your User directory by default).

![image](https://user-images.githubusercontent.com/70914096/178395871-d714ef29-8c58-402a-8b47-8a712ae871c2.png)

Click Finish, and follow any potential additional prompts. 

The VMDK will import and look similar to the following:

![image](https://user-images.githubusercontent.com/70914096/178395963-a4407afa-aa2d-44a6-a986-cccf530306f0.png)

Right-click the [root] directory under the main partition (usually the biggest partition), and select Export File Hash List.

Pick a location to save the CSV file to, and let it run. 

Once that is completed, run [this python script](https://github.com/drewwbikk/SEC480/blob/main/ingest_files.py) to ingest the file paths. 