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

# Example response:

- message to the Webhook   
![image](https://user-images.githubusercontent.com/81589649/179065459-3dc93195-a8d1-4e24-9f0e-d3aeb2a835b0.png)

- File to the Webhook   
![image](https://user-images.githubusercontent.com/81589649/179065538-a222ff5a-ca58-4f05-a738-ec00df9e7ceb.png)

- embed to the Webhook   
![image](https://user-images.githubusercontent.com/81589649/179065700-15fc277f-65ca-40a4-bae5-b0b0b0cb9af4.png)

- raw embed to the Webhook   
![image](https://user-images.githubusercontent.com/81589649/179065794-453efad0-51b9-421d-b7a0-31f7d90f296c.png)