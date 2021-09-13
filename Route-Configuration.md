# Serving Files

In the `server_root` directory chosen during the [server configuration](https://github.com/t94j0/satellite/wiki/Server-Configuration) section, place any files you want to serve as a payload.

Along with those files, optionally create a `<payload_name>.info` file. For example, if you want to host a payload called `index.html`, make `index.html.info`. `.info` files are YML which contain filtering information for the payload you are hosting.

Instead of `.info` files, you can also use a single file in the server root called pathList.yml. It uses the same format as .info files except as a list instead of a single object. Make sure to add the `path` and `hosted_file` parameters since those are automatically populated only when using .info files.

## Example pathList.yml

```
- path: /test.html
  hosted_file: folder1/test.html

- path: /cond.html
  hosted_file: cond.html
  authorized_useragents:
    - .*Mozilla.*
```


# Filtering Options

Below is a list of filtering options which can be used in `.info` files and the global conditional configuration directory.

## serve

Number of times to serve file

### Example

This will serve the file once before not allowing the file to be accessed anymore

```yaml
serve: 1
```

## authorized_useragents

List of User Agent strings to allow. This is a regex search.

### Example

All user agents with the string `Linux` will be allowed as well as the iPhone user agent.


```yaml
authorized_useragents:
  - Mozilla/5.0 (iPhone; CPU iPhone OS 12_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/12.0 Mobile/15E148 Safari/604.1
  - ".*Linux.*"
  - "^Moz*ll*$"
```

## blacklist_useragents

List of User Agent strings to block. This is a regex search, so the entire user agent does not need to be specified

### Example

```yaml
blacklist_useragents:
  - Mozilla/5.0 (iPhone; CPU iPhone OS 12_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/12.0 Mobile/15E148 Safari/604.1
```

## authorized_useragents_glob

List of User Agent strings to allow. This is a [glob](https://github.com/gobwas/glob) search

### Example

All user agents with the string `Linux` will be allowed as well as the iPhone user agent.


```yaml
authorized_useragents_glob:
  - Mozilla/5.0 (iPhone; CPU iPhone OS 12_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/12.0 Mobile/15E148 Safari/604.1
  - "*Linux*"
  - "Moz*ll*"
```

## blacklist_useragents_glob

List of User Agent strings to block. This is a [glob](https://github.com/gobwas/glob) search.

### Example

```yaml
blacklist_useragents_glob:
  - Mozilla/5.0 (iPhone; CPU iPhone OS 12_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/12.0 Mobile/15E148 Safari/604.1
  - *Mozilla*
```

## authorized_iprange

List of IPs or IP ranges who are allowed to view a file

### Example

```yaml
authorized_iprange:
  - 192.168.0.1
  - 192.168.10.1/24
```

## authorized_methods

Authorized HTTP methods

### Example

```yaml
authorized_methods:
  - GET
  - PUT
```

## authorized_headers

Dictionary of headers which must be present

### Example

```yaml
authorized_headers:
  Hacked: yes
```

The request with a header of `Hacked` and a value of `yes`, like below, would be allowed to access the payload.

```yaml
GET / HTTP/1.1
Host: google.com
Hacked: yes
...
```

## authorized_ja3

Authorized JA3 hashes to access the file. More information about JA3 can be found [here](https://github.com/salesforce/ja3).

### Example

```yaml
authorized_ja3:
  - e7d705a3286e19ea42f587b344ee6865
  - 6734f37431670b3ab4292b8f60f29984
```

## blacklist_iprange

Blacklisted IPs from accessing a payload

### Example

```yaml
blacklist_iprange:
  - 94.130.90.152
```

## prereq

Prerequisite paths which must be hit, in order, before the payload will be served.

### Example

In this case, when `/first` is requested, it is automatically served. When `/second` is accessed, the user will be served a 404 page. When `/first` is accessed, and then `/second` is accessed after, `/second` will be successfully hosted. When `/first` is accessed and then `/second` is accessed, you will finally be able to get `/payload`.

first.info

```yaml
```

second.info

```yaml
prereq:
  - /first
```

payload.info

```yaml
prereq:
  - /first
  - /second
```

## authorized_countries

Uses the [MaxMind GeoIP2](https://www.maxmind.com/en/geoip2-databases) country database to only allow access to specific countries. The ISO 3116 country codes which can be used are listed [here](https://dev.maxmind.com/geoip/legacy/codes/iso3166/).

### Example

```yaml
geoip:
  authorized_countries:
    - US
    - CA
```

## blacklist_countries

Uses the [MaxMind GeoIP2](https://www.maxmind.com/en/geoip2-databases) country database to deny access to specific countries. The ISO 3116 country codes which can be used are listed [here](https://dev.maxmind.com/geoip/legacy/codes/iso3166/).

### Example

```yaml
geoip:
  blacklist_countries:
    - CA
```

## content_type

Sets the Content-Type for the payload being served. More information about the Content-Type header can be found [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type)

### Example

```yaml
content_type: application/msword
```

## disposition

Sets Content-Disposition header for the payload. There are two sub-keys: `type` and `file_name`. `type` can either be `inline` or `attachment`. `file_name` is the name for the attachment if the attachment option is chosen

### Example


```yaml
disposition:
  type: attachment
  file_name: file.docx
```


## exec

Executes a program, gives the HTTP request to stdin, and checks stdout against an output variable.

### Example

```yaml
exec:
  script: /home/user/test.py
  output: success
```


## add_headers

Adds the header to all HTTP responses.

### Example

```yaml
add_headers:
  Accept-Encoding: gzip
```

## add_headers_success

Adds the header to an HTTP response if the page was successfully reached


## add_headers_failure

Adds the header to an HTTP response if the request was denied


## times_served

Number of times a payload has been accessed. This variable is for satellite to do record-keeping.


## not_serving

Boolean to determine if the file should be served. This is mostly used by the satellite server for record-keeping, but can be set manually to now allow a payload to be hosted.

### Example

```yaml
not_serving: true
```


## on_failure

Specifies what happens when the request does not match the prerequisites. There are two options: redirection, available through `on_failure.redirect`, and rendering a web page, available through `on_failure.render`.

### Example: Redirection

```yaml
on_failure:
  redirect: https://google.com
```

### Example: Rendering

The page rendered must meet the prereqs in the rendered page. In this example, the same request must match all preconditions for `/index.html` or else the response will be the default fail message.

```yaml
on_failure:
  render: /index.html
```


## proxy

Proxy route to a different address

### Example

```yaml
proxy: http://localhost:2222
```


## credential_capture

Pulls credentials from POST or PUT request and dumps it to `credential_capture.file_output`.

### Example

```yaml
credential_capture:
  file_output: /tmp/creds
```

# Global Conditionals

You can apply these conditional configurations for all routes using the global conditionals directory. By default, the directory is `<server_root>/conditions`. If your server root is set to `/etc/satellite`, your global conditionals directory would be `/etc/satellite/conditions`.

## Example

If you were to have a list of user agents that are known to be associated with a target CIRT as well as a list of IPs associated with ProofPoint, then you could create two files: `example_cirt_ua.yml` and `proofpoint_ip.yml`. Now, when you can share the `proofpoint_ip.yml` with Twitter, others can download and use it with ease.

```yml
# /etc/satellite/conditions/proofpoint_ip.yml
blacklist_iprange:
  - 127.0.0.1
  - 127.0.0.2
```

```yml
# /etc/satellite/conditions/example_cirt_ua.yml
blacklist_useragents:
  - ExampleBot-CIRT
```