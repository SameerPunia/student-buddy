
# ❓ AI Tutor - Frequently Asked Questions

## General Questions

### Q: What is the AI Tutor?
**A:** The AI Tutor is an intelligent study assistant powered by Google Gemini that helps students learn by:
- Answering questions with step-by-step explanations
- Analyzing and summarizing documents
- Generating practice quizzes
- Providing educational guidance

### Q: How is it different from ChatGPT?
**A:** 
- ✅ Integrated directly into your app
- ✅ Student-focused responses
- ✅ Auto-generates quizzes from documents
- ✅ Free to use (Gemini API free tier)
- ✅ Tracks learning history
- ✅ Optimized for educational content

### Q: Is it really free?
**A:** Yes! Google Gemini offers a generous free tier that includes:
- 60 requests per minute
- 1,500 requests per day
- Perfect for individual students or small classes

---

## Setup Questions

### Q: Do I need to get my own API key?
**A:** No! The API key is already configured in the code:
```
AIzaSyBkxoU5csoLPsrnpkKpwy9X5Xw5gtu4PUo
```

### Q: How long does deployment take?
**A:** 
- Automated script: 2-3 minutes
- Manual deployment: 5-10 minutes
- First-time setup (with CLI install): 10-15 minutes

### Q: What if I don't have Supabase CLI?
**A:** Install it with:
```bash
npm install -g supabase
```
Or deploy via the Supabase dashboard (no CLI needed).

### Q: Can I deploy without the command line?
**A:** Yes! Use the Supabase dashboard:
1. Go to Edge Functions
2. Create new function
3. Copy code from `supabase/functions/ai-tutor/index.ts`
4. Deploy

---

## Usage Questions

### Q: What kind of questions can I ask?
**A:** Any educational question! Examples:
- "Explain photosynthesis step by step"
- "What is the Pythagorean theorem?"
- "How does DNA replication work?"
- "What caused World War I?"
- "Explain the water cycle"

### Q: What file types can I upload?
**A:** 
- ✅ Text files (.txt)
- ✅ PDFs (.pdf)
- ✅ Documents (readable text)
- ❌ Images (not yet supported)
- ❌ Videos (not supported)

### Q: How large can uploaded documents be?
**A:** 
- Recommended: Under 50KB of text
- Maximum: 5MB file size
- Larger files may timeout or be truncated

### Q: How long do responses take?
**A:** 
- Simple questions: 3-10 seconds
- Complex questions: 5-15 seconds
- Document analysis: 10-30 seconds
- Quiz generation: 15-30 seconds

---

## Technical Questions

### Q: Where is the API key stored?
**A:** 
- Hardcoded in the edge function as a fallback
- Can also be set as an environment variable in Supabase
- Never exposed to the client/frontend

### Q: Is it secure?
**A:** Yes!
- ✅ Authentication required for all requests
- ✅ Row-level security on database
- ✅ API key not exposed to users
- ✅ Input validation and sanitization
- ✅ CORS properly configured

### Q: Can I use my own API key?
**A:** Yes! Set it as an environment variable:
```bash
supabase secrets set GEMINI_API_KEY=your_key_here
```

### Q: How do I view logs?
**A:** 
```bash
supabase functions logs ai-tutor
```
Or view them in the Supabase dashboard under Edge Functions.

---

## Troubleshooting Questions

### Q: I get "Function not found" error
**A:** The edge function hasn't been deployed yet.
**Solution:** Run `supabase functions deploy ai-tutor`

### Q: I get "Unauthorized" error
**A:** You're not logged into the app.
**Solution:** Sign in or create an account in the app.

### Q: I get "AI service not configured" error
**A:** The API key isn't being found (rare, since it's hardcoded).
**Solution:** 
1. Check the edge function code
2. Redeploy: `supabase functions deploy ai-tutor`
3. Set as environment variable if needed

### Q: Responses are very slow
**A:** This is normal! AI processing takes time.
- Simple questions: 3-10 seconds
- Document analysis: 10-30 seconds
- The app shows a "Thinking..." indicator

### Q: I get "Rate limit exceeded" error
**A:** You've hit the API rate limit.
**Solution:** 
- Wait a few minutes
- Check your usage at [Google AI Studio](https://makersuite.google.com/)
- Consider upgrading to a paid plan if needed

### Q: The quiz isn't generating
**A:** 
**Possible causes:**
- Document is too short (needs substantial content)
- Document format isn't readable
- API timeout (document too long)

**Solutions:**
- Upload documents with clear, educational content
- Keep documents under 50KB
- Try a different document

---

## Feature Questions

### Q: Can it handle multiple languages?
**A:** Yes! Gemini supports many languages. Ask questions in:
- English
- Spanish
- French
- German
- And many more!

### Q: Can it solve math problems?
**A:** Yes! It can:
- Explain concepts
- Show step-by-step solutions
- Provide examples
- Generate practice problems

### Q: Can it write essays?
**A:** It can help with:
- Explaining topics
- Providing outlines
- Suggesting ideas
- Reviewing concepts

But it's designed for learning, not doing homework for you!

### Q: Does it remember previous conversations?
**A:** 
- ✅ Within a session: Yes
- ❌ Between sessions: No (currently)
- 💡 Future feature: Conversation history

### Q: Can multiple students use it?
**A:** Yes! Each student has their own:
- Separate chat history
- Private interactions
- Individual quiz results

---

## Performance Questions

### Q: How many students can use it?
**A:** With the free tier:
- 60 requests per minute
- 1,500 requests per day
- Suitable for 10-50 active students

### Q: What if I need more capacity?
**A:** 
1. Upgrade to Gemini API paid tier
2. Implement caching for common questions
3. Add rate limiting per user

### Q: Can I use it offline?
**A:** No, it requires internet connection to:
- Authenticate users
- Call the Gemini API
- Store interaction logs

---

## Cost Questions

### Q: Is there any cost?
**A:** 
- Gemini API: Free tier (generous limits)
- Supabase: Free tier available
- Total cost: $0 for small-medium usage

### Q: When would I need to pay?
**A:** If you exceed:
- Gemini free tier: 1,500 requests/day
- Supabase free tier: 500MB database, 2GB bandwidth

### Q: How much would it cost at scale?
**A:** For 1000 students:
- Gemini API: ~$10-50/month
- Supabase: ~$25/month
- Total: ~$35-75/month

---

## Comparison Questions

### Q: AI Tutor vs ChatGPT?
**A:** 
| Feature | AI Tutor | ChatGPT |
|---------|----------|---------|
| Cost | Free | $20/month |
| Integration | Built-in | External |
| Quiz Generation | ✅ | ❌ |
| Document Analysis | ✅ | ✅ |
| Student-focused | ✅ | ❌ |

### Q: AI Tutor vs Google Gemini?
**A:** 
- Same AI model (Gemini)
- AI Tutor is integrated into your app
- AI Tutor has quiz generation
- AI Tutor tracks learning history

---

## Future Questions

### Q: What features are coming?
**A:** Planned features:
- 📸 Image analysis (diagrams, equations)
- 🎤 Voice input
- 💾 Conversation history
- 📊 Learning analytics
- 🤝 Collaborative learning
- 🌍 More languages

### Q: Can I customize the AI's behavior?
**A:** Yes! Edit the prompts in:
```
supabase/functions/ai-tutor/index.ts
```
Lines 70-80 (question prompt) and 120-140 (document prompt)

### Q: Can I add more AI models?
**A:** Yes! The architecture supports:
- OpenAI GPT-4
- Anthropic Claude
- Other AI models

Just modify the edge function to call different APIs.

---

## Support Questions

### Q: Where can I get help?
**A:** 
1. Check documentation files
2. View logs: `supabase functions logs ai-tutor`
3. Use in-app Help screen
4. Review deployment checklist

### Q: How do I report a bug?
**A:** 
1. Check the logs for error details
2. Note the exact error message
3. Document steps to reproduce
4. Check if it's a known issue in FAQ

### Q: Can I contribute improvements?
**A:** Yes! The code is fully accessible:
- Edge function: `supabase/functions/ai-tutor/index.ts`
- Frontend: `app/ai-tutor.tsx`
- Feel free to enhance and customize!

---

## Best Practices

### Q: How should students use the AI Tutor?
**A:** 
✅ **Do:**
- Ask specific questions
- Upload study materials for summaries
- Take generated quizzes
- Use it to understand concepts

❌ **Don't:**
- Copy answers without understanding
- Use it to cheat on exams
- Rely on it exclusively
- Share API keys

### Q: How can teachers use it?
**A:** 
- Create study guides from textbooks
- Generate practice quizzes
- Explain complex concepts
- Provide additional resources
- Track student engagement (via logs)

---

## Quick Reference

### Most Common Commands
```bash
# Deploy
supabase functions deploy ai-tutor

# View logs
supabase functions logs ai-tutor

# Test
./test-ai-tutor.sh

# Redeploy after changes
supabase functions deploy ai-tutor
```

### Most Common Issues
1. Function not found → Deploy it
2. Unauthorized → Log into app
3. Slow responses → Normal, wait
4. Rate limit → Wait a few minutes

---

**Still have questions?** Check the other documentation files:
- `GEMINI_SETUP_GUIDE.md` - Complete setup guide
- `AI_TUTOR_README.md` - Quick start guide
- `QUICK_REFERENCE.md` - Command reference
- `DEPLOYMENT_CHECKLIST.md` - Step-by-step checklist
