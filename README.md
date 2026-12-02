# [varnish-with-prom-exporter-docker](https://github.com/Softizy/varnish-with-prom-exporter-docker)

Varnish docker container with prometheus_varnish_exporter baked in

## Usage

```shell
docker pull ghcr.io/softizy/varnish-with-prom-exporter-docker:latest
docker run -p 8080:8080 -p 8443:8443 -p 9131:9131 -v /path/to/your.vcl:/etc/varnish/default.vcl ghcr.io/softizy/varnish-with-prom-exporter-docker:latest
```

Tag template : `{varnish-version}-{varnish-exporter-version}-{patch}`

## Upgrading from Varnish 8.x to 9.x

The image is built on Varnish Cache 9.1. Varnish 9.0 and 9.1 remove VCL features that 8.x accepted, so a VCL that loads on an 8.x image can fail to compile on this one, and the container then exits at startup. Notable removals:

- `synthetic()` (9.1): replace each call with `set resp.body += ...;` in `vcl_synth {}` and `set beresp.body += ...;` in `vcl_backend_error {}`. Use `+=`, not `=`: `synthetic()` appended to the body, while `=` replaces it, so a VCL with several calls would silently keep only the last fragment.
- `beresp.storage_hint` (9.0, previously accepted only with `vcl 4.0;`): remove any reference to it.

See the upstream guides for the full list: [Upgrading to 9.0](https://www.varnish.org/docs/whats-new/upgrading-9.0/) and [Upgrading to 9.1](https://www.varnish.org/docs/whats-new/upgrading-9.1/). They also describe runtime behavior changes that a successful compile does not reveal (absolute-form request URIs, `Content-Length` on body-less requests, IPv4-mapped addresses in ACLs, `req.max_age = 0s`).

Before replacing an 8.x image, compile your real VCL with the new image:

```shell
docker run --rm --entrypoint varnishd -v /path/to/your.vcl:/etc/varnish/default.vcl:ro ghcr.io/softizy/varnish-with-prom-exporter-docker:<new-tag> -C -f /etc/varnish/default.vcl > /dev/null
```

A non-zero exit code means the VCL must be migrated first.

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Please make sure to update tests as appropriate.

## License
[MIT](https://choosealicense.com/licenses/mit/)
