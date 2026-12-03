# MidxBanFix

Free Fire guest account tool (MIDx terminal). Runs on Termux (Android).

## Termux-এ চালানো

```bash
pkg update -y && pkg install -y python git
pkg install -y python-numpy 2>/dev/null || true
git clone https://github.com/<USERNAME>/<REPO>.git
cd <REPO>
pip install -r requirements.txt
python app.py
```

> Python 3.13 লাগবে — `.so` ফাইলগুলো Python 3.13-এর জন্য বানানো।
> চেক করো: `python --version` → 3.13.x হতে হবে।
> অ্যাকাউন্ট বানালে `accs_6.txt` ফাইলে সেভ হবে (প্রোগ্রাম নিজেই বানায়)।

## ফাইল

- `app.py` — মূল প্রোগ্রাম চালায়
- `generate_accounts.py` — অ্যাকাউন্ট জেনারেটর চালায়
- `requirements.txt` — লাইব্রেরি
- `*.so` — Android (aarch64) Python 3.13-এর জন্য কম্পাইল করা মডিউল
