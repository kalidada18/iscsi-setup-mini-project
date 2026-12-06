<p align="center"><img src="images/image1.png" alt="logo" width="200"></p>

# Install and Configure iSCSI: Step by Step Guide

**By Sujal Lamichhane** · BCS, 4th Semester

---

## Introduction

iSCSI (Internet Small Computer System Interface) sends SCSI commands over IP networks. It lets servers (**targets**) share storage with client computers (**initiators**).

### Components

| Component | Role |
|---|---|
| **Initiator** | Client that connects to an iSCSI target and uses its storage (software or hardware initiator) |
| **Target** | Server or storage device that shares storage (LUNs) over the network |
| **IQN** | Unique name for initiators and targets, formatted `iqn.yyyy-mm.naming-authority:unique-name` |
| **LUN** | Logical unit of storage presented by the target, accessible once a connection is established |

### How it works

1. **Connection:** the initiator discovers targets by IP address, broadcast or iSNS, then opens a TCP connection on port **3260**.
2. **Authentication and security:** CHAP is supported. Encryption in transit is possible but less common because of the overhead.
3. **Data transfer:** the initiator sends SCSI read and write commands, and the target serves them from the LUN.
4. **Disconnect:** sessions are closed gracefully to release resources on both sides.

### Benefits and use cases

- **Benefits:** cost-effective (existing Ethernet), scalable, high-performance, and cross-platform.
- **Use cases:** virtualization storage, backup and disaster recovery, storage consolidation.

---

## Install (iSCSI Target Server)

1. In **Server Manager**, click **Manage → Add Roles and Features**, then **Next**.
2. On **Installation Type**, keep **Role-based or feature-based installation**, then **Next**.
3. On **Server Roles**, expand **File and Storage Services → File and iSCSI Services**, select **iSCSI Target Server**, then **Next**.

   ![Select iSCSI Target Server](images/image2.png)

4. Leave the Features page at its defaults, then **Next**. On Confirmation, tick **Restart the destination server automatically if required**, then **Install**.

   ![Confirm installation](images/image3.png)

---

## Configure

An iSCSI LUN (iSCSI virtual disk) is backed by a VHD. Create it from **Server Manager**.

1. Go to **File and Storage Services → iSCSI** and click *To create an iSCSI virtual disk, start the New iSCSI Virtual Disk Wizard*.

   ![iSCSI tab](images/image4.png)

2. Select the server and the **volume**, then **Next**.

   ![Select server and volume](images/image5.png)

3. Name the virtual disk (here, `Virtual-Disk`), then **Next**.

   ![Virtual disk name](images/image6.png)

4. Set the size and choose **Dynamically expanding** so disk space isn't over-allocated, then **Next**.

   ![Size and disk type](images/image7.png)

5. On **Assign iSCSI target**, choose **New iSCSI target**, then **Next**.

   ![Assign target](images/image8.png)

6. Enter a name for the new target, then **Next**.

   ![Target name](images/image9.png)

7. Click **Add** to specify the initiator that may access this virtual disk.

   ![Specify access servers](images/image10.png)

8. In **Add initiator ID**, enter the initiator, then **OK**.

   ![Add initiator](images/image11.png)

9. The initiator shows on the access servers screen, then **Next**.

   ![Initiator listed](images/image12.png)

10. On **Enable Authentication**, CHAP or reverse CHAP is available. This lab leaves it empty, then **Next**.

    ![Authentication](images/image13.png)

11. On **Confirmation**, review and click **Create**.

    ![Confirm selections](images/image14.png)

12. When creation finishes, click **Close**.

    ![Results](images/image15.png)

The virtual disk now appears in the iSCSI tab.

![Virtual disk listed](images/image16.png)

---

## Connect from the Initiator (secondary server)

1. On the secondary server, open **Tools → iSCSI Initiator**.

   ![iSCSI Initiator](images/image17.png)

2. Enter the **IP address of the iSCSI server** and click **Quick Connect**. You are now connected to the virtual storage.

   ![Quick Connect](images/image18.png)

3. The virtual storage is ready to use.

   ![Storage in use](images/image19.png)

   ![Storage in use](images/image20.png)

---

## References

1. [YouTube walkthrough](https://youtu.be/g0BgLynXeFs)
