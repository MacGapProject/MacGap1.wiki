Send a Native User notification

### notify

    macgap.notice.notify({
      title: "Notify",
      content: "New Message!",
      sound: false // optional
    });

### close

Send a notification and then remove it from notification center:

    macgap.notice.notify({title: "title", content: "conent", id: "id"});
    macgap.notice.close("id");

Remove all notifications sent by the app:

    macgap.notice.close("*");
