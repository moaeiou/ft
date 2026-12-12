# FT

A FancyIndex theme.

## 🚀 Features

This is a fork of <https://github.com/Naereen/Nginx-Fancyindex-Theme>.

- A beautiful UI that stays fast and easy to use.
- Supports **light and dark themes**, including automatic switching, with no flash on load.
- Supports searching files on the page and keeping the term in the URL, and you can copy the current URL too.
- Only **3 steps** to get it running on any device that supports fancyindex and nginx.
- Size about only **10kb**!

## 🔧 How to use

If you are not using Debian GNU/Linux, or your package sources do not include the fancyindex module, try building nginx yourself with the fancyindex module added.

### ⬇️ First install

Make sure you are in the `root` directory set in your nginx configuration, and that you are running Debian GNU/Linux 13 or later.

```bash
apt update
apt install -y wget nginx libnginx-mod-http-fancyindex
mkdir -p ft/
cd ft/
wget -O ft.tar.zst https://github.com/moaeiou/ft/releases/latest/download/ft.tar.zst
tar --zstd -xvf ft.tar.zst
rm ft.tar.zst
cd ..
```

### ⬆️ Update

```bash
mkdir -p ft/
cd ft/
wget -O ft.tar.zst https://github.com/moaeiou/ft/releases/latest/download/ft.tar.zst
tar --zstd -xvf ft.tar.zst
rm ft.tar.zst
cd ..
```

### 📶 Nginx configuration

First, load the FancyIndex module by including the module configuration at the top of the nginx configuration:

```ini
include /etc/nginx/modules-enabled/*.conf;
```

The `location` part:

```ini
location ^~ / {
    alias /var/www/html/;
    include mime.types;
    default_type application/octet-stream;
    fancyindex on;
    fancyindex_localtime on;
    fancyindex_show_path off;
    fancyindex_exact_size off;
    fancyindex_header "/ft/header.html";
    fancyindex_footer "/ft/footer.html";
    fancyindex_ignore "ft";
}
```

Once you have confirmed the configuration is correct, save it and restart nginx:

```bash
nginx -t
systemctl restart nginx
```

## ⚖️ Terms and license

Original author: © 2016-17 Lilian Besson [Naereen](https://github.com/Naereen)

Original project license: [here](https://github.com/Naereen/Nginx-Fancyindex-Theme/blob/master/LICENSE)

This project use the same license `MIT` 
