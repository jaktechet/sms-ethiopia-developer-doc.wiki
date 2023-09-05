### # Sending SMS to a Single Phone with Curl

```php
curl -X POST "your_single_url" \
     -H "Content-Type: application/json" \
     -d "username=your_username" \
     -d "password=your_password" \
     -d "to=2519xxxxxxxxx" \
     -d "message=your_message"
```

### # Sending SMS to a Multiple Phone with Curl

```php
curl -X POST "your_list_url" \
     -H "Content-Type: application/json" \
     -d "username=your_username" \
     -d "password=your_password" \
     -d "to[]=2519xxxxxxxxx" \
     -d "to[]=2519xxxxxxxxx" \
     -d "to[]=2519xxxxxxxxx" \
     -d "message=your_message"
```