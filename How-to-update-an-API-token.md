If a user needs a new API token for whatever reason, you have to fix it using Python (sorry). The admin page won't work. To do it with Python:

```
user_id = XXX
from rest_framework.authtoken.models import Token
old_t = Token.objects.get(user_id=user_id)
old_t.delete()
Token.objects.create(user_id=user_id)
```

That'll do it.