# :protip:
Don't do build and captures.  They don't work 100% perfectly and there's lots of stray artifacts left behind.  They also are incompatible with modern management (Windows native upgrade in place will not use a captured WIM).

# Build and Capture Workflow
Below are the steps for generating a new build, and capturing it.  This workflow is to be used any time there is a new base image, or changes need to be made.

It is recommended to keep the build and capture process as simple as possible, keeping application deployments in the production task sequence, and customization handled via DCM\GPP\GPO.

## MDT
1. Download the latest version of Windows from Microsoft.
2. Add the downloaded ISO to MDT.
 1. Mount the downloaded ISO (right click, mount)
 2. Right click Operating Systems
 3. Import Operating System
 4. Full set of source files
 5. Point to the mount
3. Modify the existing Build and Capture task sequence
4. In the Install Operating System step, browse and select the new Operating System imported from the above step 2..
5. Save the task sequence
6. Update Deployment Share (right click on the MDT Deployment Share)
7. Update the offline imaging file
 1. Browse to Advanced Configuration -> Media
 2. Right click, Update Media Content
8. Deploy the new image using standard practices.  It is recommended to deploy to a VM to avoid capturing drivers or other hardware configuration.
9. When deployment is complete, perform any manual steps required to finish customizing the image.  This can include local policies, adding additional files, etc.
*Warning:* Do _not_ do anything that connects to the domain. This includes joining the domain, entering domain credentials, connecting to domain based network shares.
10. Execute the capture, and follow the steps to generate a capture WIM file.
11. When capture is complete, move the captured WIM to the deployment share (if not captured directly there.
12. Import the captured WIM:
 1. Right click Operating Systems
 2. Import Operating System
 3. Custom image file
 4. Point to the captured WIM
13. Modify the existing Production task sequence
14. In the Install Operating System step, browse and select the new Operating System imported from step 12.
15. Save the task sequence
16. Update Deployment Share (right click on the MDT Deployment Share)
17. Update the offline imaging file
 1. Browse to Advanced Configuration -> Media
 2. Right click, Update Media Content

At this point the task sequence is ready to deploy.