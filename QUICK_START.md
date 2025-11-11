
# ⚡ Quick Start Guide - AI Tutor with OpenRouter

## 🚀 5-Minute Setup

### 1️⃣ Extract & Open
```bash
# Extract ZIP file
# Open folder in VS Code
```

### 2️⃣ Install Dependencies
```bash
npm install
```

### 3️⃣ Set OpenRouter API Key
Go to: https://supabase.com/dashboard
- Project: **student-buddy**
- Edge Functions → Manage secrets
- Add: `OPENROUTER_API_KEY` = your_key

### 4️⃣ Start Development Server
```bash
npm run dev
```

### 5️⃣ Open in Expo Go
- Install Expo Go on your phone
- Scan the QR code
- Test the AI Tutor!

---

## ✅ Quick Test

1. Open AI Tutor in the app
2. Ask: "What is an algorithm?"
3. Upload a document
4. Take the generated quiz

---

## 🔧 Important Files

- **Edge Function**: `supabase/functions/ai-tutor/index.ts`
- **Client Code**: `app/ai-tutor.tsx`
- **Supabase Config**: `lib/supabase.ts`

---

## 🐛 Quick Fixes

**App won't start?**
```bash
npm cache clean --force
rm -rf node_modules
npm install
```

**AI not responding?**
- Check OpenRouter API key in Supabase secrets
- Fallback system should still work

**Can't upload files?**
- Files must be under 5MB
- Only PDF and text files supported

---

## 📱 Project Info

- **Project ID**: telrerkizvtzbxjdlyoj
- **Region**: ca-central-1
- **Edge Function**: ai-tutor (Version 39)
- **Status**: ✅ ACTIVE

---

## 🎯 What's Configured

✅ OpenRouter API integration
✅ Gemini completely removed
✅ Intelligent fallback system
✅ Document analysis
✅ Quiz generation
✅ Error handling
✅ CORS configuration

---

## 💡 Pro Tips

- The app works offline with fallback responses
- Upload smaller documents for faster processing
- Use quick action buttons for common tasks
- Clear chat to start fresh conversations

---

**Need more help?** See `OPENROUTER_SETUP_GUIDE.md`
