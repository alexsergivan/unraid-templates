# kwant templates for Unraid

[Community Applications](https://unraid.net/community/apps) template for [kwant](https://kwant.si): an open-source (AGPL-3.0), self-hosted team of AI bots in one Rust binary + SQLite.

## Install today

1. In Unraid open **Docker → Add Container**.
2. In **Template repositories** add `https://github.com/alexsergivan/unraid-templates` and save.
3. Pick **kwant** from the template dropdown, set a sign-in token (16+ characters) and click **Apply**.
4. Open the WebUI and paste the token on kwant's sign-in screen.

kwant runs as uid 10001. If it cannot write to `/mnt/user/appdata/kwant`, run `chown -R 10001:10001 /mnt/user/appdata/kwant` once.

Main repo: https://github.com/alexsergivan/kwant · Docs: https://kwant.si/docs/install · Contact: hello@kwant.si
