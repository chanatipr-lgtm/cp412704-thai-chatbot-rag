# cp412704-thai-chatbot-rag
why github bro

Local Thai chatbot with RAG - CP412704 AI Workshop II, KKU

# Local Thai Chatbot with RAG
CP412704 AI Workshop II, KKU

## Week 1 log
- Ran Qwen2.5-3B-Instruct (fp16) in Colab: `week1_local_llm_qwen.ipynb`
- Problem: GPU not available (`torch.cuda.is_available() = False`), ran on CPU
- Speed: 0.2-0.9 tokens/s (too slow for real use)
- Quality: Thai answers readable, but hallucinated on "What is LoRA?"

## Lessons
- Need GPU and/or a smaller/quantized model
- Hallucination motivates adding RAG

## Next week
- Get GPU working (Colab T4 or Kaggle), compare CPU vs GPU speed
- Try 1.5B / 4-bit quantization
- Start RAG on Thai documents
