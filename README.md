# Install and Configure iSCSI on Windows Server

**Step-by-step lab guide** · **By Sujal Lamichhane**

> This guide explains how to create an iSCSI virtual disk on a Windows Server and connect to it from a second Windows computer. It follows the screenshots and steps in this project. Server names, IP addresses, disk sizes, and credentials are intentionally left as values for your own lab.

## Contents

- [Project overview](#project-overview)
- [How iSCSI works](#how-iscsi-works)
- [Key terms](#key-terms)
- [Requirements and preparation](#requirements-and-preparation)
- [Part 1: Install the iSCSI Target Server role](#part-1-install-the-iscsi-target-server-role)
- [Part 2: Create and configure a virtual disk](#part-2-create-and-configure-a-virtual-disk)
- [Part 3: Connect from the initiator](#part-3-connect-from-the-initiator)
- [Part 4: Make a new disk usable in Windows](#part-4-make-a-new-disk-usable-in-windows)
- [Verify the connection](#verify-the-connection)
- [Security and data-safety notes](#security-and-data-safety-notes)
- [Troubleshooting](#troubleshooting)
- [Project files and reference](#project-files-and-reference)

## Project overview

This lab uses two computers on a network:

- **Target server:** provides a virtual disk to another computer.
- **Initiator:** connects to the target and accesses the disk.

```text
+-------------------------+      iSCSI over TCP (port 3260)      +-------------------------+
| Windows Server          |  --------------------------------->  | Windows initiator       |
| iSCSI Target Server role|                                      | iSCSI Initiator         |
| Virtual disk (VHD/VHDX) |  <---------------------------------  | Connected disk / volume |
+-------------------------+                                      +-------------------------+
```

The target's virtual disk is backed by a VHD file stored on the target server. The initiator does **not** normally open that VHD file as a file. It connects to the iSCSI target, and Windows presents the exported storage as a disk device.

## How iSCSI works

iSCSI carries SCSI storage commands across an IP network. In simple terms, it lets one computer provide a disk to another computer without installing that disk inside the second computer. The initiator sends read and write requests; the target maps those requests to the virtual disk and returns the results.

This is **block storage**, not a shared folder. A shared folder exposes files over a file-sharing protocol; an iSCSI LUN exposes a disk device. Once connected, the initiator may need to bring the disk online and create a file system before it can store files.

The usual connection uses TCP port **3260**. Both computers must be able to communicate over the network, and the target must permit the intended initiator to connect.

## Key terms

| Term | Plain-language explanation |
|---|---|
| **iSCSI** | A protocol that carries SCSI storage commands over an IP network. |
| **Target** | The service on the storage server that presents storage to clients. |
| **Initiator** | The client computer or software that connects to an iSCSI target. |
| **Virtual disk** | The storage object created on the target server. In this lab, Windows stores it in a VHD-backed file. |
| **LUN** | The logical disk made available through the target. The initiator sees the LUN as a disk device. |
| **IQN** | An iSCSI Qualified Name: a unique identifier for a target or initiator, commonly formatted like `iqn.yyyy-mm.naming-authority:unique-name`. |
| **Portal** | The target server's network address used by an initiator to discover or connect to targets. |
| **CHAP** | An optional challenge-response authentication method. It helps authenticate a connection but does **not** encrypt storage traffic. |

## Requirements and preparation

Before starting, prepare the following:

1. **A target computer** running a Windows Server version that provides the iSCSI Target Server role. You need administrator access to install roles and create virtual disks.
2. **An initiator computer** with the Windows iSCSI Initiator available. The screenshots in this guide show Windows Server Manager; menu names can vary slightly between Windows versions.
3. **A network path** between the computers. Find the target server's IP address or DNS name. In a managed environment, use a stable address so the initiator can find the target again.
4. **Storage space on the target.** Choose a volume with enough capacity for the VHD-backed virtual disk. A separate data volume is preferable to filling the operating-system volume.
5. **A plan for access control.** Decide which initiator is allowed to connect. In the lab source, access is specified using the initiator's address; the wizard may also offer an IQN-based identity.

> **Important:** This is a learning guide, not a complete production deployment design. Read [Security and data-safety notes](#security-and-data-safety-notes) before using iSCSI for important data.

## Part 1: Install the iSCSI Target Server role

Do these steps on the **target server**. The role makes Windows Server able to publish virtual disks to iSCSI clients.

1. Open **Server Manager**.
2. Select **Manage → Add Roles and Features**.
3. Continue through the wizard. Choose **Role-based or feature-based installation**, then select the target server.
4. Expand **File and Storage Services → File and iSCSI Services**.
5. Select **iSCSI Target Server**. Accept any required feature additions, continue through the wizard, and click **Install**.
6. Restart only if Windows requests it or your server policy requires it.

The screenshots below show the role selection and confirmation pages.

![Select the iSCSI Target Server role](images/image2.png)

![Confirm the role installation](images/image3.png)

## Part 2: Create and configure a virtual disk

After installing the role, create the disk and define which initiator can access it.

1. In **Server Manager**, open **File and Storage Services → iSCSI**.
2. Select the link to start the **New iSCSI Virtual Disk Wizard**.

   ![Open the iSCSI virtual disk wizard](images/image4.png)

3. Select the target server and a volume on which to store the backing virtual disk. Make sure that volume has enough free space.

   ![Select the server and volume](images/image5.png)

4. Enter a descriptive virtual-disk name, such as `Virtual-Disk`.

   ![Name the virtual disk](images/image6.png)

5. Set the virtual disk's capacity. The source lab uses **Dynamically expanding** storage. This means the virtual disk can present its configured maximum size to the initiator while its backing file grows as data is written. It still needs enough real free space over time; monitor the target volume so it does not run out of space.

   ![Choose the disk size and type](images/image7.png)

6. On **Assign iSCSI target**, choose **New iSCSI target** if you do not already have a target for this lab.

   ![Assign the virtual disk to a new target](images/image8.png)

7. Give the target a clear name. This name helps you identify it when connecting from the initiator.

   ![Name the iSCSI target](images/image9.png)

8. Add the initiator that is allowed to access this target. Use the intended initiator's identifier; the screenshots show adding an initiator address. If the wizard offers an IQN, you can find the initiator's IQN in the initiator computer's **iSCSI Initiator Properties → Configuration** tab. Do not grant access to unknown computers or broad networks.

   ![Specify which initiator can access the target](images/image10.png)

   ![Add the initiator identity](images/image11.png)

   ![Review the allowed initiator](images/image12.png)

9. On **Enable Authentication**, the source lab leaves authentication blank. For a controlled classroom demonstration, follow your instructor's lab requirements. For real use, configure appropriate authentication and network restrictions; see [Security and data-safety notes](#security-and-data-safety-notes).

   ![Authentication settings](images/image13.png)

10. Review the selections and choose **Create**. When the wizard finishes, close the results page.

    ![Confirm the virtual disk and target](images/image14.png)

    ![Creation results](images/image15.png)

11. Return to the **iSCSI** page in Server Manager and confirm that the virtual disk and target are listed.

    ![Virtual disk listed in Server Manager](images/image16.png)

The backing disk is stored as a virtual-disk file on the target server. This screenshot shows an example storage location. The initiator should access the disk through iSCSI; it should not open or mount the backing file directly.

![Example of the target-side virtual-disk file](images/image20.png)

## Part 3: Connect from the initiator

Do these steps on the **initiator computer**. Connecting logs the computer into the target; it does not by itself create a drive letter or file system.

1. Open **Server Manager → Tools → iSCSI Initiator**. On some Windows editions, search for **iSCSI Initiator** from the Start menu.

   ![Open iSCSI Initiator from Server Manager](images/image17.png)

2. If Windows asks to start the Microsoft iSCSI service, allow it. The service is required for discovery and connections.
3. In the iSCSI Initiator window, enter the target server's IP address or DNS name. Depending on the window, use **Quick Connect** or the **Discovery** tab's **Discover Portal** option.
4. Select the intended target from the discovered list and choose **Connect**. Confirm that its status changes to **Connected**. Add it to Favorite Targets or enable a persistent connection only if you want Windows to reconnect to it after restart.

   ![Example of a connected target in iSCSI Initiator](images/image18.png)

If no target appears, check the target address, network path, target access list, authentication settings, and TCP port 3260. See [Troubleshooting](#troubleshooting).

## Part 4: Make a new disk usable in Windows

A successful iSCSI login makes the LUN available to Windows, but a **new, blank** disk may still need to be brought online, initialized, partitioned, and formatted before it appears as a drive. These steps change the disk, so first make sure you selected the correct disk.

1. On the initiator, open **Disk Management** (for example, right-click Start and select **Disk Management**, or run `diskmgmt.msc`).
2. Look for a new disk whose capacity matches the virtual disk you created. If it is **Offline**, bring it online.
3. If—and only if—it is a new blank disk showing **Not Initialized**, initialize it. **GPT** is generally the recommended partition style for modern Windows systems.
4. In unallocated space on that new disk, create a **New Simple Volume**, choose a drive letter, and format it with a file system suitable for your use (for a typical Windows data volume, NTFS is common).
5. Confirm that the new volume appears in File Explorer, then test with a small, non-critical file.

> **Data-loss warning:** Never initialize, partition, or format a disk that may contain data. If the disk is not clearly new and blank, stop and investigate before making changes. Formatting can erase data.

The following screenshot is an example of Disk Management. Verify on your own initiator that the iSCSI disk appears as a separate disk; do not assume that a connection alone means the volume is ready.

![Example Disk Management view](images/image19.png)

## Verify the connection

Check the setup from both computers:

- **On the target:** Server Manager's iSCSI page lists the virtual disk and its target.
- **On the initiator:** iSCSI Initiator shows the target as **Connected**.
- **In Disk Management:** the LUN appears as a separate disk with the expected capacity. If it is a new blank disk, complete the safe initialization and formatting steps above.
- **After setup:** create and read a small test file on the new volume. Do not use valuable data until access controls and backups are in place.

## Security and data-safety notes

- The original lab leaves CHAP disabled. That is not a secure default for a production network. Limit access to the intended initiator and configure authentication according to your environment.
- CHAP authenticates a connection; it does **not** encrypt the data being transferred. Keep iSCSI traffic on a trusted, restricted network. Do not expose TCP port 3260 to the public internet.
- Restrict firewall access to the required initiator systems and target. Avoid broad allow rules when a narrow rule is possible.
- Never put real CHAP secrets, passwords, private keys, or sensitive server details in this repository.
- Do not have multiple non-clustered computers write to the same ordinary file-system LUN at the same time. Without a cluster-aware file system and coordinated access, this can corrupt data.
- Disconnect cleanly: stop using the volume and close files before disconnecting the iSCSI session. Keep backups of important data.
- A dynamically expanding disk can grow until the target volume runs out of physical space. Monitor free space on the target.

## Troubleshooting

| Symptom | Checks to try |
|---|---|
| The target server is not discovered | Confirm the target IP/DNS name, network connectivity, that the iSCSI Target Server role is installed, and that TCP port 3260 is permitted between these computers. |
| The target appears but connection fails | Confirm the initiator is allowed in the target's access list. Check CHAP settings on both computers; credentials must match if CHAP is enabled. |
| The initiator says **Connected**, but no disk is visible | Refresh Disk Management, check whether the disk is offline, and confirm that the virtual disk is assigned to the target you connected to. Do not initialize or format an unknown disk. |
| The disk is visible but has no drive letter | In Disk Management, inspect its partition and volume state. Assign a drive letter only if the correct volume already exists and doing so is appropriate. |
| The target disk becomes unavailable or fills up | Check the target server's storage volume and free space, especially when using a dynamically expanding virtual disk. Review the target and initiator connection status. |
| It worked before but does not reconnect after restart | Check the initiator service and whether the target was added as a Favorite Target or configured for persistent login. Confirm the target server is available. |

## Project files and reference

- [`iSCSIConfig-sujal.docx`](iSCSIConfig-sujal.docx) — original project document.
- [`images/`](images/) — screenshots used in this guide.

**Reference:** [YouTube walkthrough](https://youtu.be/g0BgLynXeFs)
