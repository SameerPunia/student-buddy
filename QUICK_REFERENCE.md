
# 🚀 AI Tutor - Quick Reference Card

## 📦 One-Line Deploy

```bash
supabase functions deploy ai-tutor
```

## 🔑 API Key

```
AIzaSyBkxoU5csoLPsrnpkKpwy9X5Xw5gtu4PUo
```

## 📁 Important Files

| File | Purpose |
|------|---------|
| `supabase/functions/ai-tutor/index.ts` | Edge function code |
| `app/ai-tutor.tsx` | Frontend UI |
| `GEMINI_SETUP_GUIDE.md` | Full setup guide |
| `AI_TUTOR_README.md` | Quick start guide |
| `deploy-ai-tutor.sh` | Automated deployment |
| `test-ai-tutor.sh` | Test script |

## 🎯 Common Commands

```bash
# Deploy
supabase functions deploy ai-tutor

# View logs
supabase functions logs ai-tutor

# View logs (live)
supabase functions logs ai-tutor --follow

# Set API key
supabase secrets set GEMINI_API_KEY=AIzaSyBkxoU5csoLPsrnpkKpwy9X5Xw5gtu4PUo

# Link project
supabase link --project-ref YOUR_PROJECT_REF

# Login
supabase login
```

## 🧪 Test Requests

### Simple Question
```bash
curl -X POST https://YOUR_PROJECT_REF.supabase.co/functions/v1/ai-tutor \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question": "What is 2+2?", "type": "question"}'
```

### Document Analysis
```bash
curl -X POST https://YOUR_PROJECT_REF.supabase.co/functions/v1/ai-tutor \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content": "Your document text here", "fileName": "test.txt", "type": "document"}'
```

## 🔍 Troubleshooting

| Error | Solution |
|-------|----------|
| "Function not found" | Run `supabase functions deploy ai-tutor` |
| "Unauthorized" | Check authentication in app |
| "AI service not configured" | Verify API key is set |
| Slow responses | Normal (3-30s depending on complexity) |
| "Rate limit exceeded" | Wait a few minutes, check API quota |

## 📊 Expected Response Times

- Simple questions: 3-10 seconds
- Complex questions: 5-15 seconds
- Document analysis: 10-30 seconds
- Quiz generation: 15-30 seconds

## ✅ Success Indicators

- ✅ Questions get detailed responses
- ✅ Documents are summarized
- ✅ Quizzes are generated
- ✅ No error messages
- ✅ Responses are educational

## 🆘 Quick Help

1. **Check logs**: `supabase functions logs ai-tutor`
2. **Redeploy**: `supabase functions deploy ai-tutor`
3. **Test**: `./test-ai-tutor.sh`
4. **Docs**: See `GEMINI_SETUP_GUIDE.md`

## 🔗 Useful Links

- [Supabase Dashboard](https://app.supabase.com/)
- [Google AI Studio](https://makersuite.google.com/)
- [Gemini API Docs](https://ai.google.dev/docs)
- [Supabase Edge Functions](https://supabase.com/docs/guides/functions)

## 📱 In-App Testing

1. Open app
2. Navigate to **AI Tutor**
3. Try these questions:
   - "What is photosynthesis?"
   - "Explain Newton's laws"
   - "What is the Pythagorean theorem?"
4. Upload a document
5. Take the generated quiz

## 🎓 Example Questions

**Science:**
- "Explain the water cycle step by step"
- "What is cellular respiration?"
- "How does DNA replication work?"

**Math:**
- "Explain the Pythagorean theorem with examples"
- "What is the quadratic formula?"
- "How do you solve linear equations?"

**History:**
- "Explain the causes of World War I"
- "What was the Industrial Revolution?"
- "Who was Alexander the Great?"

**Language:**
- "Explain the difference between metaphor and simile"
- "What are the parts of speech?"
- "How do you write a thesis statement?"

---

**Need more help?** Check `GEMINI_SETUP_GUIDE.md` for detailed instructions.

**Ready to deploy?** Run `./deploy-ai-tutor.sh`

**Want to test?** Run `./test-ai-tutor.sh`
