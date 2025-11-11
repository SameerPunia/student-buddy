
# 🚀 START HERE - OpenRouter AI Tutor Setup

## 📦 What You Have

✅ Complete Student Buddy app with OpenRouter AI integration
✅ All Gemini code removed
✅ Edge Function deployed and ready
✅ Intelligent fallback system (works without API key)
✅ No errors, no syntax issues

---

## 🎯 What You Need to Do

Follow these steps **exactly** to get your app running:

---

## Step 1: Extract the ZIP File

1. Download the ZIP file from Natively
2. Right-click and select "Extract All" (Windows) or double-click (Mac)
3. Choose a location (e.g., Desktop or Documents)
4. Open **VS Code**
5. Click **File → Open Folder**
6. Select the extracted folder

---

## Step 2: Install Dependencies

1. In VS Code, open the **Terminal** (View → Terminal)
2. Type this command and press Enter:

```bash
npm install
```

3. Wait for installation to complete (2-5 minutes)
4. You should see "added XXX packages"

---

## Step 3: Set OpenRouter API Key (IMPORTANT!)

### Option A: Using Supabase Dashboard (Recommended)

1. Open your browser and go to: https://supabase.com/dashboard
2. Click on your project: **student-buddy**
3. In the left sidebar, click **Edge Functions**
4. Click the **Manage secrets** button (top right)
5. Click **Add new secret**
6. Enter:
   - **Name**: `OPENROUTER_API_KEY`
   - **Value**: Your OpenRouter API key
7. Click **Save**

### Option B: Using Supabase CLI

If you have Supabase CLI installed:

```bash
supabase secrets set OPENROUTER_API_KEY=your_api_key_here --project-ref telrerkizvtzbxjdlyoj
```

### ⚠️ Don't Have an OpenRouter API Key?

**No problem!** The app will still work using the intelligent fallback system. You can:
- Get a free API key at: https://openrouter.ai/
- Or skip this step and use the app with fallback responses

---

## Step 4: Start the Development Server

1. In the VS Code terminal, type:

```bash
npm run dev
```

2. Wait for the server to start (30-60 seconds)
3. You should see a QR code in the terminal

---

## Step 5: Open in Expo Go

### On Your Phone:

1. **Install Expo Go**:
   - **iPhone**: Download from App Store
   - **Android**: Download from Google Play Store

2. **Scan the QR Code**:
   - **iPhone**: Open Camera app → Point at QR code → Tap notification
   - **Android**: Open Expo Go app → Tap "Scan QR Code" → Point at QR code

3. **Wait for App to Load** (1-2 minutes first time)

---

## Step 6: Test the AI Tutor

1. Open the app on your phone
2. Tap on **AI Tutor** in the bottom navigation
3. Try these tests:

### Test 1: Ask a Question
Type: "What is an algorithm?"
Expected: Detailed explanation

### Test 2: Get a Study Tip
Tap the "Study Tip" quick action button
Expected: Helpful study advice

### Test 3: Upload a Document
1. Tap "Upload Document"
2. Select a text file or PDF
3. Wait for analysis (10-30 seconds)
4. Review summary, key points, and quiz

### Test 4: Take a Quiz
After uploading a document:
1. Tap "Start Quiz"
2. Answer the questions
3. View explanations
4. See your score

---

## ✅ Success Indicators

You'll know it's working when:
- ✅ App loads without errors
- ✅ AI Tutor screen appears
- ✅ Questions get responses
- ✅ Documents can be uploaded
- ✅ Quizzes are generated

---

## 🐛 Troubleshooting

### Problem: "npm install" fails

**Solution**:
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Problem: QR code doesn't appear

**Solution**:
- Press `Ctrl+C` to stop the server
- Run `npm run dev` again
- Make sure you're in the correct folder

### Problem: App won't load in Expo Go

**Solution**:
- Make sure phone and computer are on the same WiFi
- Try running `npm run dev` again
- Clear Expo Go cache: Settings → Clear cache

### Problem: AI Tutor not responding

**Solution**:
- Check if OpenRouter API key is set correctly
- The fallback system should still work
- Check internet connection
- Look for error messages in the app

### Problem: Can't upload documents

**Solution**:
- Make sure file is under 5MB
- Only PDF and text files are supported
- Check file permissions on your device

---

## 📱 App Features

Once running, you can use:

- **AI Tutor**: Ask questions, upload documents, take quizzes
- **Tasks**: Create and manage to-do items
- **Notes**: Take notes with checklists and file uploads
- **Calendar**: View and manage events
- **Whiteboard**: Collaborate with others in real-time
- **Profile**: Manage your account settings

---

## 🎯 Important Notes

1. **OpenRouter API Key**: Optional but recommended for best AI responses
2. **Fallback System**: App works without API key using built-in knowledge
3. **Internet Required**: For AI features (fallback works offline)
4. **File Size**: Keep documents under 5MB
5. **Response Time**: AI responses take 5-30 seconds

---

## 📊 Project Information

- **Project ID**: telrerkizvtzbxjdlyoj
- **Region**: ca-central-1
- **Edge Function**: ai-tutor (Version 39, ACTIVE)
- **Status**: ✅ Ready to use

---

## 📖 Additional Help

Need more details? Check these files:

- **OPENROUTER_SETUP_GUIDE.md** - Complete setup guide
- **QUICK_START.md** - Quick reference
- **README.md** - Full app documentation
- **VERIFICATION_CHECKLIST.md** - Technical verification

---

## 🎉 You're Done!

If you've completed all steps above, your AI Tutor is ready to use!

**Enjoy your AI-powered study companion! 📚✨**

---

## 💡 Pro Tips

1. **Ask Specific Questions**: The more specific your question, the better the answer
2. **Upload Study Materials**: Upload lecture notes for summaries and quizzes
3. **Use Quick Actions**: Tap quick action buttons for common tasks
4. **Take Quizzes**: Test your knowledge with AI-generated quizzes
5. **Study Tips**: Ask for study tips when you need motivation

---

## 🆘 Still Having Issues?

1. Check the troubleshooting section above
2. Review the OPENROUTER_SETUP_GUIDE.md
3. Make sure all steps were followed exactly
4. Verify your OpenRouter API key is correct
5. Check the Expo terminal for error messages

---

**Happy Learning! 🚀📚**
