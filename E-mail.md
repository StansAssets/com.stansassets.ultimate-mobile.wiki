Send an e-mail API is a bit different because it will give us a possibility to add recipients.
```csharp
    UM_ShareUtility.SendMail( "My E-mail Subject", "This is my text to share", "mail1@gmail.com, mail2@gmail.com", textureForPost);
```
**Note**: You can also use HTML format for your e-mail. See the example bellow:
```csharp
    UM_ShareUtility.SendMail( "My E-mail Subject", "This is my text to share <br> <strong> html text </strong>", "mail1@gmail.com, mail2@gmail.com", textureForPost);
```