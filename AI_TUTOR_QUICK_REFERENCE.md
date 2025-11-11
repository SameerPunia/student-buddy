
# AI Tutor Quick Reference Card

## 🚀 Deploy
```powershell
.\deploy-ai-tutor.ps1
```

## 🧪 Test
```powershell
.\test-ai-tutor.ps1
```

## 📊 View Logs
```bash
supabase functions logs ai-tutor
```

## 🔄 Redeploy
```bash
supabase functions deploy ai-tutor --no-verify-jwt
```

## 🔑 Set API Keys
```bash
# Gemini API Key
supabase secrets set GEMINI_API_KEY="your_key_here"

# Service Role Key
supabase secrets set SUPABASE_SERVICE_ROLE_KEY="your_key_here"
```

## 🔗 Function URL
```
https://telrerkizvtzbxjdlyoj.supabase.co/functions/v1/ai-tutor
```

## 📝 Test with cURL
```bash
# Test question
curl -X POST "https://telrerkizvtzbxjdlyoj.supabase.co/functions/v1/ai-tutor" \
  -H "Content-Type: application/json" \
  -d '{"type":"question","question":"What is AI?"}'
```

## ❌ Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| Function not found | Not deployed | Run `.\deploy-ai-tutor.ps1` |
| AI service not configured | Missing GEMINI_API_KEY | Set via `supabase secrets set` |
| Service not configured | Missing SERVICE_ROLE_KEY | Set via `supabase secrets set` |
| Rate limit | Too many requests | Wait a few seconds |
| Timeout | Network issue | Check connection, try again |

## ✅ Success Checklist

- [ ] Supabase CLI installed
- [ ] Logged into Supabase
- [ ] Project linked
- [ ] GEMINI_API_KEY set
- [ ] SUPABASE_SERVICE_ROLE_KEY set
- [ ] Function deployed
- [ ] Tests passing
- [ ] Working in app

## 💡 Usage Tips

### Questions
- Be specific and clear
- One question at a time
- Include context if needed

### Documents
- Text files or PDFs only
- Max 5MB size
- Well-formatted text works best

### Quizzes
- Upload comprehensive documents
- Review explanations
- Retake to reinforce learning

## 🆘 Need Help?

1. Check logs: `supabase functions logs ai-tutor`
2. Run tests: `.\test-ai-tutor.ps1`
3. Read guide: `AI_TUTOR_DEPLOYMENT_GUIDE.md`
4. Redeploy: `.\deploy-ai-tutor.ps1`

---

**Remember:** The AI Tutor is in public mode - no authentication required! 🎓✨
