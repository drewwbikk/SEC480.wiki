## Windows

Obtain an ISO for a Windows-type OS installation. 

> Optional: Follow the steps outlined [here](https://github.com/drewwbikk/SEC480/wiki/ISOs#windows-10) to download and create a Windows 10 iso. 

Then, a VM must be created so Windows can be installed to a virtual hard disk (vmdk file).

Here are the steps for VirtualBox:

Create a new Virtual Machine, input the name, and select the OS Type and Version. 

![Win10VMCreation](https://user-images.githubusercontent.com/70914096/178395452-6cee1141-4083-4127-9861-74afc60c153a.png)

Make sure Create a virtual hard disk now is selected. Click Create and it will open the prompt to create the virtual disk. Ensure VMDK is selected.

![Win10VMCreation2](https://user-images.githubusercontent.com/70914096/178395537-c49b2ca2-aca8-404a-a35d-f50bab5327c0.png)

Once then VM is created, attach the Windows ISO you created earlier in the Settings of the VM -> Storage. Attach the ISO to the DVD drive. 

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

Once that is completed, run [this python script](https://github.com/drewwbikk/SEC480/blob/main/ingest_files.py) to ingest the file paths. Instructions to run this script are linked [here](https://github.com/drewwbikk/SEC480/wiki#ingest_filespy).

## Unix

Obtain an ISO for a Unix/Linux-type OS installation.

> 💡 This process will be the same for all Unix-based operating systems.

> Optional: Follow the steps outlined [here](https://github.com/drewwbikk/SEC480/wiki/ISOs#ubuntu-server) to download and create an Ubuntu Server 22.04 LTSR iso. 

Then, a VM must be created so Ubuntu can be installed to a virtual hard disk (vmdk file).

Here are the steps for VirtualBox:

Create a new Virtual Machine, input the name, and select the OS Type and Version. 

![UbuntuVMCreation](https://user-images.githubusercontent.com/70914096/182495400-699174d8-9555-47d1-a398-02d292a7fe8b.png)

Make sure Create a virtual hard disk now is selected. Click Create and it will open the prompt to create the virtual disk. Ensure VMDK is selected.

![UbuntuVMCreation2](https://user-images.githubusercontent.com/70914096/182495495-39591663-0916-4981-b4da-431848f8926e.png)

Once then VM is created, attach the ISO you created earlier in the Settings of the VM -> Storage. Attach the ISO to the DVD drive. 

![UbuntuVMCreation3](https://user-images.githubusercontent.com/70914096/182495576-47d564bf-9ef3-46b9-984c-f4ec40ef10f1.png)

Start the VM and install the OS you chose by following the prompts. When the OS is finished installing, restart and login.

While the OS is installing, download [this bash script](https://github.com/drewwbikk/SEC480/blob/main/test_files.bash). You'll need to run this script on the VM. There are a couple of ways to get the file on the VM. For this project, attaching a USB drive to the VM will work great. Follow the steps below.

Attach the USB device that has the script on it in VirtualBox. Use the screenshots below for reference:

![VMUSBMounting1](https://user-images.githubusercontent.com/70914096/182496062-c6901461-92ca-4f91-8a76-531337228c24.png)

![VMUSBMounting2](https://user-images.githubusercontent.com/70914096/182496094-7506f675-cfdd-493b-a2f2-fa9547c7a93b.png)

Run the following commands as the root user to mount the USB drive to `/media/usb`:

> 💡 The following commands are specific to Ubuntu Linux. Other Unix-type OSs will sometimes have slightly different commands.

```
mkdir /media/usb
mount /dev/sdb1 /media/usb
```

Enter the directory and run the script.

```
bash test_files.bash
```

The script will output a file named `file_list.csv` to the home directory of the user. Copy that file to the USB drive.

```
cp <home_directory>/file_list.csv /media/usb/
```

Then, unmount the device from the OS and shutdown the VM.

> 💡 The following commands are specific to Ubuntu Linux. Other Unix-type OSs will sometimes have slightly different commands.

```
umount /media/usb
shutdown now
```

Finally, run [this python script](https://github.com/drewwbikk/SEC480/blob/main/ingest_files.py) to ingest the file paths. Instructions to run this script are linked [here](https://github.com/drewwbikk/SEC480/wiki#ingest_filespy).