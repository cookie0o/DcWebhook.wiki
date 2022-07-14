# Commands:  

- Import module:  
`from main.DcWebhook import *`  

- Define Values
```
Values.webhook = "https://discord.com/api/webhooks/your-webhook"   
Values.output_mode = "*"
*:   
All               ; Values.output_mode = "1"   
Only Errors       ; Values.output_mode = "2"   
Only Successes    ; Values.output_mode = "3"
Nothing           ; Values.output_mode = "4"
```

- Send a message to the Webhook
```
DcWebhook.send_message("*")   
*:  
Your message  e.g.; Hello World!
```

- Send a file to the Webhook   
```
DcWebhook.send_File(r"*")
*:
Your File  e.g.; C://your-folder/image.png
# If this wont work use DcWebhook.send_file(r"*")
```

- Send a embed to the Webhook
```
DcWebhook.send_embed(title, content, thumbnail, image, color)
Example    e.g.; (
    "Test title",
    "Test embed content",
    "https://your-image-thumbnail.com",
    "https://your-image.com",
    0xFF0000,
    )
```

- Send a raw embed to the Webhook
```
DcWebhook.send_raw_embed(payload)
Example    e.g.;
DcWebhook.send_raw_embed({
    "embeds": [
        {
        "title": "This is a Test title.",
        "description": "This is a test raw embed.",
        "color": 0x00FFFF,
        "thumbnail": {
            "url": "https://your-image-thumbnail.com",
        },
        "image": {
            "url": "https://your-image.com"
        },
        }
    ]
    })
```

***

