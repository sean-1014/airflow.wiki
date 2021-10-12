## Airflow API
Airflow also has an API that you can communicate with.

In Airflow 1.x, it is called the [experimental REST API](https://airflow.apache.org/docs/apache-airflow/1.10.15/rest-api-ref.html). By Airflow 2.x, this experimental API has been deprecated in favor of the [stable API](https://airflow.apache.org/docs/apache-airflow/2.2.0/stable-rest-api-ref.html).

## Enabling the Experimental API
To enable the API, which denies all requests by default in Airflow 1.x, add these configurations to the `airflow.cfg`
```
[api]
# How to authenticate users of the API. Default value denies all API
# requests (airflow.api.auth.backend.deny_all)
auth_backend = airflow.contrib.auth.backends.password_auth
```
Password authentication will require `flask-bcrypt` to be installed as well.

### API Users in the Experimental API
One quirk of the experimental REST API is that user accounts tied to use of the API are separate from the user accounts in the RBAC UI. To create an API user, run this Python snippet

```python
import airflow
from airflow import models, settings
from airflow.contrib.auth.backends.password_auth import PasswordUser

user = PasswordUser(models.User())
user.username = 'new_user_name'
user.email = 'new_user_email@example.com'
user.password = 'set_the_password'
session = settings.Session()
session.add(user)
session.commit()
session.close()
exit()
```