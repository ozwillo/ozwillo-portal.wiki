### Portal

```aidl
    kernel:
      error_401_uri: ${conf.localhost.baseUrl}/my
    datacore:
      adminUserRefreshToken: changeit
      nonce: changeit
```

### Kernel

Mongo :
- create a _client_secret_ and keep it on your portal config
- create a new _app_instance_ with some specificity : 
    - `application_id` *must* be equal to `portal`
    - `id`, `portal_id` need to have same value, they will represent the brandId
- create a new _service_ which refer to your _app_instance_ through the `instance_id`
- create a new _brand_info_ object which contain colors of your portal for the login pages

Kernel source :
- add logo image in the `oasis-webapp/src/main/resources/oasis-ui/images/logo` with this format : large_[application_id].png, small_[application_id].png
