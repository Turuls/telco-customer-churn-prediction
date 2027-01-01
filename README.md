# Telco Müşteri Kaybı (Churn) Tahmini

IBM Telco Customer Churn veri seti (7.043 müşteri) ile müşteri kaybını tahmin eden ve riskli müşterileri segmentlere ayıran bir çalışma.

## Yöntem
- Veri temizliği ve keşifsel analiz
- Yeni değişkenler: kıdem grubu, toplam ek hizmet sayısı, güvenlik/destek sahipliği
- %80/%20 stratified train-test ayrımı
- Logistic Regression, XGBoost ve LightGBM karşılaştırması

## Sonuçlar
| Model | Test ROC-AUC |
|---|---|
| Logistic Regression | 0,8426 |
| LightGBM | 0,8332 |
| XGBoost | 0,8202 |

Test setinde 117 yüksek riskli müşteri belirlendi. %30 elde tutma ve kişi başı 20 $ teklif varsayımıyla yaklaşık 34,5 bin $ yıllık ciro korunabilir (maliyet 2.340 $). Bu bir senaryodur, gerçekleşmiş sonuç değildir.

## Çalıştırma
```bash
pip install -r requirements.txt
jupyter notebook churn.ipynb
```
Veri `kagglehub` ile indirilir (`blastchar/telco-customer-churn`).
