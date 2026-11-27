# তথ্য দিগন্ত — ১০০% GitHub-Only Remotion Studio (No Render Needed!)

Render বা কোনো এক্সটার্নাল সার্ভার ছাড়াই **একটাই GitHub রিপোতে** ওয়েব অ্যাপ (GitHub Pages) + ভিডিও রেন্ডারার (GitHub Actions) + ডাউনলোড/হিস্টরি (GitHub Releases)।

## মাত্র ৩ ধাপে সেটআপ

### ধাপ ১: নতুন GitHub রিপোতে ফাইল আপলোড
1. GitHub-এ নতুন একটি **Public** রিপো তৈরি করো (যেমন: `tathya-diganta-studio`)।
2. এই ZIP-এর সব ফাইল (`docs/` ও `.github/workflows/render.yml` সহ) রিপোর `main` ব্রাঞ্চে আপলোড করো।

### ধাপ ২: GitHub Pages ও Actions পারমিশন চালু
1. রিপোর **Settings → Pages**-এ যাও:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` এবং ফোল্ডার `/docs` সিলেক্ট করে **Save** করো।
   - ১–২ মিনিটের মধ্যে তোমার ওয়েব অ্যাপ লাইভ হয়ে যাবে: `https://<username>.github.io/<repo>/`
2. রিপোর **Settings → Actions → General → Workflow permissions**-এ গিয়ে **Read and write permissions** চালু করে **Save** করো।

### ধাপ ৩: ওয়েব অ্যাপে একবার টোকেন বসানো
1. GitHub → **Settings → Developer settings → Personal access tokens → Tokens (classic)** থেকে `repo` এবং `workflow` পারমিশন দিয়ে একটি টোকেন বানাও।
2. তোমার লাইভ GitHub Pages ওয়েব অ্যাপ খুলে **⚙ সেটআপ** বাটনে ক্লিক করে টোকেনটি সেভ করো (রিপোর নাম অটো ডিটেক্ট হয়ে যাবে, আর টোকেন শুধু তোমার নিজের ব্রাউজারে সেভ থাকবে)।
3. ব্যস! এখন যেকোনো Remotion প্রজেক্ট ZIP আপলোড করলেই ওই একই রিপোতে রেন্ডার হয়ে সরাসরি **⬇ MP4 ডাউনলোড বাটন** চলে আসবে!
