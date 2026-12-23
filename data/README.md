# mjp মডুলার JSON ডেটাবেজ গাইড

প্রতিটি সেকশন সংক্ষিপ্ত ও একরূপ নামে (`mjp*.json`) আলাদা JSON ফাইলে রাখা হয়েছে যাতে আপডেট করা সহজ হয়।

## মূল ইনডেক্স ফাইল
- `../mjpd.json` — `erfanali-dev/mjp` রিপোজিটরিতে থাকা সব ফাইলের `lazyLinks` ইনডেক্স।

## ফাইল তালিকা (কোন ফাইলে কী রাখবেন)
| ফাইল | সেকশন |
| --- | --- |
| `data/mjpjc.json` | চাকরির বিজ্ঞপ্তি (Job Circulars) |
| `data/mjpca.json` | সাম্প্রতিক সাধারণ জ্ঞান (Current Affairs) |
| `data/mjpdm.json` | দৈনিক MCQ (Daily MCQ) |
| `data/mjpep.json` | বিগত সালের প্রশ্নপত্র তালিকা (Exam Papers) |
| `data/mjpmt.json` | মক টেস্ট (Mock Tests) |
| `data/mjpsm.json` | স্টাডি নোট ও ম্যাটেরিয়াল (Study Materials) |
| `data/mjpfc.json` | ফ্ল্যাশকার্ড (Flashcards) |
| `data/mjpvg.json` | ভাইভা ও লিখিত গাইড (Viva & Written) |
| `data/mjpvs.json` | YouTube ভিডিও সমাধান ও সেটিংস (Video Solutions) |
| `data/mjpan.json` | অ্যাপ ঘোষণা ও নোটিশ (Announcements) |
| `data/s/mjpsbd.json` | বাংলাদেশ বিষয়াবলি (`BD_GK`) |
| `data/s/mjpsin.json` | আন্তর্জাতিক বিষয়াবলি (`INTL_GK`) |
| `data/s/mjpsbn.json` | বাংলা ভাষা ও সাহিত্য (`BANGLA`) |
| `data/s/mjpsen.json` | ইংরেজি (`ENGLISH`) |
| `data/s/mjpssc.json` | বিজ্ঞান ও তথ্যপ্রযুক্তি (`SCIENCE_ICT`) |
| `data/s/mjpsmt.json` | গণিত ও মানসিক দক্ষতা (`MATH`) |
| `data/s/mjpsge.json` | ভূগোল, পরিবেশ ও নৈতিকতা (`GEO_ETHICS`) |
| `data/p/mjppb46.json` | ৪৬তম বিসিএস প্রশ্নপত্র (`bcs_46`) |

## আপডেট করার নিয়ম
১. যে সেকশন আপডেট করবেন শুধু সেই `mjp*.json` ফাইলটি এডিট করুন।
২. `mjpd.json` ফাইলে `"version"` ১ বাড়ান এবং শুধু ওই ফাইলের লিংকের `?v=1` বাড়িয়ে `?v=2` করুন।
৩. পুরোনো কোনো তথ্য লুকাতে চাইলে মুছে না দিয়ে `"isPublished": false` সেট করুন।
৪. কোনো ফাইল ২ MB-এর কাছাকাছি হলে `*Url`-এর বদলে `*Pages: [".../part1.json", ".../part2.json"]` ব্যবহার করুন।
