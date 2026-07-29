# Yapay Zeka Destekli RAG Tabanlı Flashcard Üretici

Bu proje, kullanıcının sağladığı dokümanlardan (PDF, TXT, DOCX vb.) yola çıkarak doğal dil işleme (NLP) ve **Retrieval-Augmented Generation (RAG)** mimarisi kullanarak otomatik çalışma kartları (flashcard) üreten tam yığın (full-stack) bir bitirme projesidir.

## 🚀 Özellikler
* **Dinamik Belge Yükleme ve Vektör İndeksleme**: FastAPI üzerinden yüklenen belgeler `Llama-Index` ve `HuggingFace` (intfloat/multilingual-e5-small) kullanılarak vektör veri tabanına işlenir.
* **Sınava Özel Soru Üretimi**: LGS, YKS, KPSS, YDS ve Standart formatlara göre zorluk derecesi ve dil kuralı ayarlanmış özel promptlar ile kart üretimi.
* **Çoklu LLM Desteği ve Karşılaştırma**: Üretim için `Groq (Llama-3.3-70b-versatile)` ana model olarak kullanılırken, lokal olarak `Qwen2.5-1.5B-Instruct` modeliyle de karşılaştırmalı analizler yapılmıştır.
* **Akademik Model Değerlendirmesi**: Modellerin başarısı `ROUGE`, `BLEU`, `BERTScore`, `WER` metrikleriyle ve `RAGAS` (Faithfulness, Context Precision/Recall) çerçevesiyle detaylı olarak incelenmiştir.
* **Mobil Arayüz**: Flutter ile geliştirilen mobil uygulama üzerinden belgeler yüklenebilir ve "Flip-Card" (ön yüz: soru, arka yüz: cevap) animasyonlarıyla interaktif çalışma yapılabilir.
* **Veritabanı Kaydı**: Üretilen flashcard'lar geçmişe dönük erişim için SQLite (`my_flashcards.db`) üzerine kaydedilir.

## 🛠 Kullanılan Teknolojiler
* **Frontend**: Flutter, Dart
* **Backend**: FastAPI, Uvicorn, Python
* **Yapay Zeka & RAG**: Llama-Index, Langchain, Groq API, HuggingFace
* **Metrikler & Analiz**: Evaluate, Ragas, Pandas, Seaborn
* **Veritabanı**: SQLite

## 📂 Proje Yapısı
* **Model Değerlendirme (Jupyter Notebooks)**: RAG pipeline kurulumu, Embedding modellerinin (e5-small, bge-m3, MiniLM) karşılaştırılması ve LLM çıktı değerlendirmelerini içeren defterler.
* **Backend (FastAPI)**: Llama-Index RAG motorunu barındıran sunucu tarafı (`/upload-document` ve `/generate-flashcard` endpoint'leri).
* **Frontend (Flutter)**: Kullanıcıların belge yüklemesini, konu ve sınav türü seçerek flashcard üretmesini sağlayan ve flip-card tasarımı barındıran mobil arayüz.

## ⚙️ Kurulum ve Çalıştırma

### 1. Backend Kurulumu
Öncelikle gerekli Python kütüphanelerini yükleyin:
```bash
pip install fastapi uvicorn nest-asyncio pydantic llama-index llama-index-llms-langchain langchain-groq llama-index-embeddings-huggingface python-multipart
