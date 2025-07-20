If you need to enable attachments on a public catalog item (or record producer), this app is for you.

Attachments in the Service Portal are uploaded to a endpoint named `ngk_attachments`. This endpoint however does not allow guest-users (aka role `public`) to upload attachments, no matter if you had ACLs on `sys_attachment` allowing them to do so or not.\
This application redirects the upload (only for guest users!) to a custom endpoint named `/api/x_376096_sc_pubatt/upload` where your ACL configurations are respected.

This endpoint mimics the OOTB one, as such providing functionality to:
- add & rename [HTTP POST]
- list & delete [HTTP GET]

This application has a dependency on my Multipart library: https://github.com/kr4uzi/ServiceNow-Multipart \
Essentially, this app is responsible for splitting the incoming upload (on the endpoint above) into the selected files. Almost all fileuploads (especially form-based) are multipart requests: https://en.wikipedia.org/wiki/MIME#Multipart_messages

If you do not want to think about a robust public attachment policy, you can also install this application:\
https://github.com/kr4uzi/ServiceNow-Guest-Attachments

This app provides you properties to configure:
- on which tables a guest user is allowed to upload attachments (default: sc_cart_item)
- what file types are allowed e.g. only pdf/txt/etc. (default: all)
- max. number of attachments per guest

Upload sequence:
```mermaid
sequenceDiagram
actor Guest
Guest ->> Catalog Item: upload attachment
Catalog Item ->> Pub Cat Item: upload to<br>/api/x_376096_sc_pubatt/upload
Pub Cat Item ->> Multipart: parse request
Multipart ->> Pub Cat Item: files
Pub Cat Item ->> sys_attachment: insert
sys_attachment ->> Guest Attachments: validate<br>(upload-limit, mime-type, ...)
Guest Attachments ->> sys_attachment: validated
sys_attachment ->> Pub Cat Item: attachment sys_id
Pub Cat Item ->> Catalog Item: attachment inserted
Catalog Item ->> Guest: upload successful
```
