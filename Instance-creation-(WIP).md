### Portal

- create a new entry in the `confs` map:

```yaml
confs:
  [...]
  my-portal:
    isDefaultConf: false
    baseUrl: http://<portal domain name>
    baseImageUrl: ${confs.myportal.baseUrl}/media
    defaultIconUrl: ${confs.myportal.baseUrl}/img/noicon.png
    web:
      googleTag: UA-111222333-1
      home: https://www.somewebsite.fr
      sitemap:
        url_footer: ${confs.myportal.web.home}/footer.json
    kernel:
      client_id: <portal instance id>
      client_secret: <portal instance secret>
      callback_uri: ${confs.myportal.baseUrl}/callback
      post_logout_redirect_uri: ${confs.myportal.baseUrl}/fr/store
      home_uri: ${conf.myportal.baseUrl}
      error_401_uri: ${conf.myportal.baseUrl}/my
    datacore:
      adminUserRefreshToken: <refresh token for this portal instance>
      nonce: changeit
    opendata:
      url: https://opendata.somedomain.fr
```

### Kernel

Mongo :
- create a _client_secret_ and keep it on your portal config
- create a new _app_instance_ with some specificity : 
    - `application_id` *must* be equal to `portal`
    - `id`, `portal_id` need to have same value, they will represent the brandId
- create a new _service_ which refer to your _app_instance_ through the `instance_id`
- create a new _brand_info_ object which contain colors of your portal for the login pages :

```json
{
  "brand_id":"<portal instance id>",
  "main_color":"#2C55A2",
  "main_color_dark":"#E62984",
  "text_color":"#FFF",
  "footer_text_color":"#FFF",
  "button_text_color":"#FFF",
  "main_background_color":"#2C55A2",
  "footer_background_color":"#E62984",
  "text_color_hover":"#555",
  "background_color_hover":"#eee",
  "claim_required_text_color":"#f01d11",
  "claim_need_auth_text_color":"black",
  "error_background_color":"#f4511e",
  "error_text_color":"white",
  "warning_background_color":"#f0ad4e",
  "warning_text_color":"white",
  "success_text_color":"#5cb85c",
  "portal_base_uri":"https://<portal domain name>/",
  "mail_from":"<email>"
}
```

Kernel source :
- add logo image in the `oasis-webapp/src/main/resources/oasis-ui/images/logo` with this format : large_[application_id].png, small_[application_id].png
