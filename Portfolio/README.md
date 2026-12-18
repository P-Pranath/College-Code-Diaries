# 🌐 My college portfolio

[← Both college projects](../README.md) · [Placement Database →](../Placement-Database/)

I wanted to be able to text my friends **“Hey, check out my website”** and follow it up with an actual link. So I built this page.

## Take a lap around the page

It’s all in [index1.php](./index1.php). Start at the intro, scroll through my skills and education, then follow the links to GitHub and LeetCode to see what I was working on. The page ends with a contact form.

The styling combines Bootstrap, [my stylesheet](./css/style.css), and a few rules at the top of the page itself.

## What happens when you hit Send Message?

The page’s `sendEmail()` function collects the name, email, subject, and message. jQuery posts them to [sendEmail.php](./sendEmail.php) without reloading the page. The PHP handler uses [PHPMailer](./PHPMailer/) to send the message over SMTP.

## Preview locally

With PHP installed, run this from the folder containing `index1.php`.

```sh
php -S 127.0.0.1:8000
```

Open [the portfolio](http://127.0.0.1:8000/index1.php). Browsing the page doesn’t require a database or email setup.

- **Images and résumé** — The page references `img/`, `lib/`, and `Resume.pdf`. These are missing from this copy, so some visuals and the CV download won’t work.
- **Contact form** — Set `SMTP_USERNAME` to your Gmail address and `SMTP_PASSWORD` to a new app password in the PHP server environment. Keep both out of Git. The form sends mail to that same account and uses the visitor address for replies. Without both variables, delivery is disabled.
