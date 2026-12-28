# Voice Studio BD — Text to Voice

নিজের ব্যবহারের জন্য বানানো ব্যক্তিগত Text to Voice সাইট। ElevenLabs-এর Text to Speech
পেজের layout অনুসরণ করে নিজের ব্র্যান্ডে তৈরি (নাম, লোগো, লেখা সব নিজের)।

## যা আছে
- বাংলা ও English লেখা থেকে ভয়েস (ডিভাইস/ব্রাউজারের আসল voice দিয়ে)
- Voice বাছাই: All / বাংলা / English ফিল্টার, খোঁজা, নমুনা শোনা
- Auto / বাংলা / English ভাষা বাছাই, লেখা দেখে নিজে ভাষা ধরা
- Speed ও Pitch slider, play / pause / resume / stop
- Preset লেখা, অক্ষর ও শব্দ গণনা, আনুমানিক সময়
- History (শুধু নিজের ব্রাউজারে জমা থাকে), আবার শোনা ও মোছা
- লেখা কপি ও .txt ডাউনলোড

## সীমা
- ভয়েস ডিভাইসেই তৈরি হয়, তাই সরাসরি MP3 download হয় না, শুধু শোনা যায়।
- ভয়েসের মান ফোনে থাকা বাংলা/English voice-এর ওপর নির্ভর করে। বাংলা voice না থাকলে
  ফোনের Settings থেকে Google Speech Services-এ বাংলা voice download করতে হবে।
- কোনো login, credit বা payment নেই। সাইটে কোনো সার্ভার নেই; history/settings
  থাকে শুধু ব্যবহারকারীর নিজের ব্রাউজারে (localStorage)।

## চালানো
`index.html` ফাইলটা ব্রাউজারে খুললেই চলবে। GitHub Pages-এও একই ফাইল থেকে সাইট চলে।
