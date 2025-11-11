
# AI Tutor Deployment & Usage Guide

## 🚀 Quick Start

### Prerequisites
- Supabase CLI installed
- Logged into Supabase
- Project ID: `telrerkizvtzbxjdlyoj`

### Deploy in 3 Steps

1. **Run the deployment script:**
   ```powershell
   .\deploy-ai-tutor.ps1
   ```

2. **Wait for deployment to complete** (usually takes 1-2 minutes)

3. **Test in your app** - Navigate to AI Tutor and ask a question!

---

## 📋 What the Script Does

The `deploy-ai-tutor.ps1` script performs the following steps:

1. ✅ **Checks Supabase CLI** - Verifies CLI is installed
2. ✅ **Verifies Login** - Ensures you're logged into Supabase
3. ✅ **Links Project** - Connects to your Supabase project
4. ✅ **Sets Environment Variables** - Configures API keys:
   - `GEMINI_API_KEY` - For Google Gemini AI
   - `SUPABASE_SERVICE_ROLE_KEY` - For database access
5. ✅ **Verifies Files** - Checks edge function exists
6. ✅ **Deploys Function** - Uploads to Supabase (public mode, no JWT)

---

## 🔧 Manual Deployment (If Script Fails)

If the PowerShell script doesn't work, deploy manually:

### Step 1: Login to Supabase
```bash
supabase login
```

### Step 2: Link Your Project
```bash
supabase link --project-ref telrerkizvtzbxjdlyoj
```

### Step 3: Set Environment Variables

**Option A: Via CLI**
```bash
supabase secrets set GEMINI_API_KEY="AIzaSyBkxoU5csoLPsrnpkKpwy9X5Xw5gtu4PUo"
supabase secrets set SUPABASE_SERVICE_ROLE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InRlbHJlcmtpenZ0emJ4amRseW9qIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImlhdCI6MTc1NzU1Nzg4NywiZXhwIjoyMDczMTMzODg3fQ.HkMiau2ZNlGrQUD8CKMYtCy5ythAIvY6ms96AH7wf78"
```

**Option B: Via Supabase Dashboard**
1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project
3. Navigate to **Project Settings** → **Edge Functions**
4. Click **Add Secret**
5. Add both secrets:
   - Name: `GEMINI_API_KEY`, Value: `AIzaSyBkxoU5csoLPsrnpkKpwy9X5Xw5gtu4PUo`
   - Name: `SUPABASE_SERVICE_ROLE_KEY`, Value: (your service role key)

### Step 4: Deploy the Function
```bash
supabase functions deploy ai-tutor --no-verify-jwt
```

The `--no-verify-jwt` flag is important - it allows the function to work in public mode without authentication.

---

## ✅ Using AI Tutor in Natively

### Will You Get Errors?

**No, you should NOT get errors if:**
- ✅ The edge function is deployed successfully
- ✅ Environment variables are set correctly
- ✅ You have internet connection
- ✅ The Gemini API key is valid

### Common Issues & Solutions

#### 1. "Edge Function Not Found" Error
**Cause:** Function not deployed or deployment failed

**Solution:**
```powershell
# Redeploy the function
supabase functions deploy ai-tutor --no-verify-jwt

# Check deployment status
supabase functions list
```

#### 2. "AI Service Not Configured" Error
**Cause:** `GEMINI_API_KEY` not set or invalid

**Solution:**
- Set the key via CLI or Dashboard (see Step 3 above)
- Verify the key is correct
- Redeploy after setting: `supabase functions deploy ai-tutor --no-verify-jwt`

#### 3. "Service Not Configured" Error
**Cause:** `SUPABASE_SERVICE_ROLE_KEY` not set

**Solution:**
- Set the service role key (see Step 3 above)
- Redeploy the function

#### 4. Rate Limit Errors
**Cause:** Too many requests to Gemini API

**Solution:**
- Wait a few seconds between requests
- The free tier has rate limits
- Consider upgrading Gemini API plan if needed

#### 5. Network/Timeout Errors
**Cause:** Poor internet connection or Supabase/Gemini downtime

**Solution:**
- Check your internet connection
- Try again in a few moments
- Check [Supabase Status](https://status.supabase.com/)

---

## 🎯 Features You Can Use

### 1. Ask Questions
- Type any question in the chat
- Get step-by-step explanations
- Receive examples and tips

**Example Questions:**
- "Explain photosynthesis step by step"
- "How do I solve quadratic equations?"
- "What is the difference between mitosis and meiosis?"

### 2. Upload Documents
- Click "Upload Document" button
- Select a text file or PDF
- Get automatic summary, key points, and quiz

**Supported Formats:**
- Text files (.txt)
- PDF documents (.pdf)
- Maximum size: 5MB

### 3. Take Quizzes
- After uploading a document, start the quiz
- Answer multiple-choice questions
- Get instant feedback and explanations
- See your score at the end

### 4. Quick Actions
- **Explain Concept** - Pre-fills prompt for explanations
- **Create Quiz** - Pre-fills prompt for quiz generation
- **Upload Document** - Opens file picker

---

## 🔍 Testing the Deployment

### Test via cURL (Command Line)

**Test Question:**
```bash
curl -X POST "https://telrerkizvtzbxjdlyoj.supabase.co/functions/v1/ai-tutor" \
  -H "Content-Type: application/json" \
  -d '{"type":"question","question":"Explain cloud scalability"}'
```

**Expected Response:**
```json
{
  "response": "Cloud scalability refers to..."
}
```

### Test via PowerShell

```powershell
$body = @{
    type = "question"
    question = "What is photosynthesis?"
} | ConvertTo-Json

$response = Invoke-RestMethod -Uri "https://telrerkizvtzbxjdlyoj.supabase.co/functions/v1/ai-tutor" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body

$response
```

### Test in the App
1. Open Student Buddy app
2. Navigate to **AI Tutor** from the home screen
3. Type a question: "What is gravity?"
4. Press Send
5. You should receive a detailed explanation

---

## 📊 Monitoring & Logs

### View Function Logs
```bash
# View recent logs
supabase functions logs ai-tutor

# Follow logs in real-time
supabase functions logs ai-tutor --follow
```

### Check Function Status
```bash
# List all functions
supabase functions list

# Get function details
supabase functions inspect ai-tutor
```

---

## 🔒 Security Notes

### Public Mode
The AI Tutor is deployed in **public mode** (no JWT verification). This means:
- ✅ Anyone can use it without logging in
- ✅ Easier to test and use
- ⚠️ No user tracking or rate limiting per user
- ⚠️ API costs apply to all usage

### Recommended for Production
If you want to restrict access:

1. **Remove `--no-verify-jwt` flag** when deploying:
   ```bash
   supabase functions deploy ai-tutor
   ```

2. **Update client code** to send auth token:
   ```typescript
   const { data: { session } } = await supabase.auth.getSession();
   
   const response = await fetch('https://telrerkizvtzbxjdlyoj.supabase.co/functions/v1/ai-tutor', {
     method: 'POST',
     headers: {
       'Content-Type': 'application/json',
       'Authorization': `Bearer ${session?.access_token}`
     },
     body: JSON.stringify({ type: 'question', question: 'What is AI?' })
   });
   ```

3. **Update edge function** to verify auth:
   ```typescript
   // Get user from JWT
   const authHeader = req.headers.get('Authorization');
   if (!authHeader) {
     return new Response(JSON.stringify({ error: 'Unauthorized' }), { status: 401 });
   }
   
   const token = authHeader.replace('Bearer ', '');
   const { data: { user }, error } = await supabase.auth.getUser(token);
   
   if (error || !user) {
     return new Response(JSON.stringify({ error: 'Invalid token' }), { status: 401 });
   }
   ```

---

## 💡 Tips for Best Results

### For Questions:
- Be specific and clear
- Ask one question at a time
- Include context if needed
- Example: "Explain Newton's First Law with real-world examples"

### For Documents:
- Use well-formatted text documents
- Keep documents under 5MB
- Ensure text is readable (not scanned images)
- PDFs with actual text work best

### For Quizzes:
- Upload comprehensive documents for better questions
- Review explanations after each question
- Retake quizzes to reinforce learning

---

## 🆘 Getting Help

### Check Logs First
```bash
supabase functions logs ai-tutor
```

### Common Log Messages

**✅ Success:**
```
🚀 AI Tutor function invoked
📝 Request type: question
❓ Processing question: What is...
✅ Gemini response received
✅ Response prepared successfully
```

**❌ Errors:**
```
❌ GEMINI_API_KEY not found in environment
❌ Gemini API error: 400
❌ Failed to parse AI response as JSON
```

### Still Having Issues?

1. **Verify deployment:**
   ```bash
   supabase functions list
   ```

2. **Check secrets:**
   ```bash
   supabase secrets list
   ```

3. **Redeploy:**
   ```bash
   supabase functions deploy ai-tutor --no-verify-jwt
   ```

4. **Test with cURL** (see Testing section above)

---

## 📚 Additional Resources

- [Supabase Edge Functions Docs](https://supabase.com/docs/guides/functions)
- [Google Gemini API Docs](https://ai.google.dev/docs)
- [Supabase CLI Reference](https://supabase.com/docs/reference/cli)

---

## ✨ Summary

**You will NOT get errors in Natively if:**
1. ✅ You run `deploy-ai-tutor.ps1` successfully
2. ✅ Both environment variables are set
3. ✅ The function deploys without errors
4. ✅ You have internet connection

**The AI Tutor will work seamlessly for:**
- Answering questions with detailed explanations
- Summarizing uploaded documents
- Generating key points from content
- Creating practice quizzes
- Providing step-by-step learning guidance

**Enjoy your AI-powered study companion! 🎓✨**
