# Royal-Travel-Guide-Photos-Sylhet

সিলেট বিভাগের places ও hotels-এর ছবি — Royal Travel Guide প্লাগইনের asset library
(Rafin Tours, https://www.rafintours.com)।
মূল repo: `Royal-Technologies/Royal-Travel-Guide-Photos` (সব বিভাগের মিলিত manifest ওখানে)।

## গঠন

প্রতিটা place/hotel-এর ছবি তার নিজের নামের (slug) ফোল্ডারে:

```
places/<slug>/01-<hash>-1200.webp
places/<slug>/01-<hash>-600.webp
hotels/<slug>/01-<hash>-1200.webp
hotels/<slug>/01-<hash>-600.webp
manifest.csv
manifest.json
```

- বড় ছবি: সবচেয়ে বড় দিক সর্বোচ্চ 1200px, WebP optimize করা।
  আসল ছবি 1200px-এর বেশি হলে অনুপাত ঠিক রেখে ছোট করা হবে,
  ছোট ছবি বড় করা হবে না।
- Thumbnail: সবচেয়ে বড় দিক সর্বোচ্চ 600px, WebP।
- ছবি বদলালে overwrite নয়, নতুন hash-এ নতুন ফাইল।
- প্রতিটা ছবির source ও license manifest-এ থাকবে।

## ব্যবহার

```
https://cdn.jsdelivr.net/gh/Royal-Technologies/Royal-Travel-Guide-Photos-Sylhet@main/places/<slug>/01-<hash>-1200.webp
```

প্লাগইনের ডাটাবেসে পুরো URL নয়, শুধু repo-র নাম আর relative path
রাখতে হবে; URL বানানো হবে base URL setting/filter থেকে।
