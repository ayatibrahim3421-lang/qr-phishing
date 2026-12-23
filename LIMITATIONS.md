# Limitations, ethics and AI-assistance disclosure

**Limitations**
1. QR images are synthetic renders, not camera photos; distortions are simulated.
2. Benign and malicious URLs come from different sources.
3. Distortion and attack results use one seed and 1,000 / 500 images; differences of a few points are noise.
4. Bootstrap and McNemar tests treat images as independent although sites are correlated; true intervals may be wider.
5. Attacks are digital, white-box, 10-step and non-adaptive; the black/white rounding defence only works against an attacker who does not know it.
6. One QR decoder (OpenCV).
7. The dataset was changed after seeing strong over-fitting on the first dataset (Study A); the lower gap on the main study cannot be attributed to the data alone.
8. Licence of PhiUSIIL to be verified.

**Ethics.** No URL is visited or opened. Data are public and loaded inside the cloud notebook. The attacks run only on our own models.

**AI-assistance disclosure.** Parts of the code, the analysis and the drafting were produced with the assistance of an AI model (Anthropic's Claude) under the author's supervision. The author ran all experiments and is responsible for the content. *(Adjust to the course AI policy.)*
