# Download files based on a flow

The interface allows you to download a file based on a flow. 
This is not limited to Text to anything, but can download any file that the user has access to.

## Interface

When adding a field you can select the download interface:

![image](https://github.com/user-attachments/assets/b085f16e-aa9a-4c83-aa0e-069d01aef8f0)

After selecting this the following fields will be shown:
- Label, this is the button label of the download button
- Flow, the flow will be triggered and is expected to give back a file id as text (see below for more explaination)

## Example Flow

The flow should be a webhook with the post method:

![image](https://github.com/user-attachments/assets/5d0e7a5a-a5bc-4fc8-b3d1-4ca531d14c6f)

Then the last node should return the file id that the user should download.
Here is a full example:

<img src="https://github.com/user-attachments/assets/23690c71-5e97-4715-b8db-be5c4ab6c440" width="33%">
<img src="https://github.com/user-attachments/assets/df74b1f2-5491-482b-8f26-c34a68805522" width="33%">
<img src="https://github.com/user-attachments/assets/0a5e05a2-15a2-4484-889a-2aa3b3f7f2e1" width="33%">

By default all Text to anything operation will return the file ID.