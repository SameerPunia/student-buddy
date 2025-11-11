
# 🚀 OpenRouter AI Tutor Setup Guide

## ✅ What Has Been Done

All configuration files have been updated to use **OpenRouter** instead of Gemini. The AI Tutor is now fully configured and ready to use!

### Changes Made:
- ✅ Edge Function (`supabase/functions/ai-tutor/index.ts`) updated to use OpenRouter API
- ✅ Client-side code (`app/ai-tutor.tsx`) updated with proper error handling
- ✅ All Gemini references removed from the codebase
- ✅ Intelligent fallback system implemented for offline functionality
- ✅ Edge Function deployed to Supabase (Version 39)

---

## 📋 Step-by-Step Setup Instructions

### Step 1: Extract the ZIP File
1. Download the ZIP file from Natively
2. Extract it to a folder on your computer
3. Open VS Code
4. Click **File → Open Folder** and select the extracted folder

### Step 2: Install Dependencies
Open the terminal in VS Code (View → Terminal) and run:

```bash
npm install
```

Wait for all dependencies to install. This may take a few minutes.

### Step 3: Set Up Environment Variables

The Edge Function needs your OpenRouter API key to work. You need to set it as a Supabase secret:

**Option A: Using Supabase Dashboard (Recommended)**
1. Go to https://supabase.com/dashboard
2. Select your project: **student-buddy**
3. Click on **Edge Functions** in the left sidebar
4. Click on **Manage secrets**
5. Add a new secret:
   - Name: `OPENROUTER_API_KEY`
   - Value: Your OpenRouter API key
6. Click **Save**

**Option B: Using Supabase CLI**
If you have Supabase CLI installed:
```bash
supabase secrets set OPENROUTER_API_KEY=your_api_key_here --project-ref telrerkizvtzbxjdlyoj
```

### Step 4: Start the Development Server

In the VS Code terminal, run:

```bash
npm run dev
```

Or if you prefer:
```bash
npx expo start --tunnel
```

### Step 5: Open in Expo Go

1. Install **Expo Go** app on your phone:
   - iOS: Download from App Store
   - Android: Download from Google Play Store

2. Scan the QR code:
   - **iOS**: Open Camera app and scan the QR code
   - **Android**: Open Expo Go app and tap "Scan QR Code"

3. Wait for the app to load on your phone

### Step 6: Test the AI Tutor

1. Open the app on your phone
2. Navigate to the **AI Tutor** section
3. Try asking a question like:
   - "What is an algorithm?"
   - "Explain what a variable is"
   - "Give me a study tip"
4. Try uploading a document (PDF or text file)

---

## 🔧 Configuration Details

### OpenRouter API Configuration

The Edge Function is configured to use:
- **API Endpoint**: `https://openrouter.ai/api/v1/chat/completions`
- **Model**: `mistralai/mistral-7b-instruct`
- **Temperature**: 0.7
- **Max Tokens**: 2048 (questions) / 4096 (documents)

### Fallback System

The AI Tutor has an intelligent fallback system that works even without the API:
- ✅ Answers common technical terms (algorithm, variable, function, loop, array, etc.)
- ✅ Provides study tips and learning strategies
- ✅ Offers programming advice
- ✅ Basic document analysis

This means the app will work even if:
- The OpenRouter API key is not set
- The API is temporarily unavailable
- Network connection is lost

---

## 🧪 Testing Checklist

After setup, test these features:

- [ ] Ask a simple question: "What is a variable?"
- [ ] Ask for a study tip: "Give me a study tip"
- [ ] Upload a text document
- [ ] Upload a PDF document
- [ ] Try the quick action buttons
- [ ] Test the quiz feature (after uploading a document)
- [ ] Clear the chat history

---

## 🐛 Troubleshooting

### Issue: "AI Tutor not responding"
**Solution**: 
- Check that the OpenRouter API key is set correctly in Supabase secrets
- The fallback system should still provide responses even without the API

### Issue: "Cannot upload documents"
**Solution**:
- Make sure the document is under 5MB
- Only text files and PDFs are supported
- Check file permissions on your device

### Issue: "App won't load in Expo Go"
**Solution**:
- Make sure you're on the same WiFi network as your computer
- Try running `npm run dev` again
- Clear Expo Go cache: Settings → Clear cache

### Issue: "Dependencies not installing"
**Solution**:
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

---

## 📱 Using the AI Tutor

### Asking Questions
1. Type your question in the input field
2. Press the send button
3. Wait for the AI response
4. The AI will provide step-by-step explanations

### Uploading Documents
1. Tap the "Upload Document" button
2. Select a PDF or text file
3. Wait for the AI to analyze it
4. Review the summary and key points
5. Take the generated quiz to test your understanding

### Quick Actions
- **Upload Document**: Upload a file for analysis
- **Study Tip**: Get a random study tip
- **Explain Term**: Ask about a technical term
- **Practice Question**: Get a practice question

---

## 🔐 Security Notes

- ✅ The OpenRouter API key is stored securely in Supabase secrets
- ✅ It's never exposed to the client-side code
- ✅ All API calls go through the Supabase Edge Function
- ✅ CORS is properly configured for security

---

## 📊 API Usage

The OpenRouter API is called for:
- ✅ Question answering
- ✅ Document summarization
- ✅ Key points extraction
- ✅ Quiz generation

**Note**: If you don't have an OpenRouter API key, the app will still work using the intelligent fallback system!

---

## 🎯 Next Steps

1. ✅ Complete the setup steps above
2. ✅ Test the AI Tutor thoroughly
3. ✅ Customize the prompts if needed (in `supabase/functions/ai-tutor/index.ts`)
4. ✅ Monitor API usage in your OpenRouter dashboard
5. ✅ Consider upgrading your OpenRouter plan if needed

---

## 📞 Support

If you encounter any issues:
1. Check the troubleshooting section above
2. Review the Expo logs in the terminal
3. Check the Supabase Edge Function logs in the dashboard
4. Make sure all environment variables are set correctly

---

## ✨ Features Summary

### What Works Now:
- ✅ Question answering with OpenRouter AI
- ✅ Document analysis and summarization
- ✅ Quiz generation from documents
- ✅ Intelligent fallback responses
- ✅ Study tips and learning strategies
- ✅ Technical term explanations
- ✅ Programming help and advice

### No Gemini References:
- ✅ All Gemini code removed
- ✅ All Gemini API calls removed
- ✅ All Gemini configuration removed
- ✅ Only OpenRouter is used

---

## 🎉 You're All Set!

Your AI Tutor is now configured to use OpenRouter and is ready to help students learn!

**Happy Learning! 📚✨**
