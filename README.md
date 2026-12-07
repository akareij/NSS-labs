# Networks and Systems Security – E-Portfolio

**Areij Khan**

A weekly log of the practical work from the Networks and Systems Security module. Each week has its own folder with a Jupyter notebook containing:
- the code
- its output (evidence that it ran)
- notes on the security principles involved
- a reflection

## Weekly log

| Week | Topic | What I built / tested | Notebook |
|---|---|---|---|
| 1 | Foundations of Computer Security | CIA triad case studies; Python basics; password checker; Caesar cipher | [Week 1](Week-01-Foundations-of-Computer-Security/Week01_Foundations_of_Computer_Security.ipynb) |
| 2 | Foundations of Network Security | RSA by hand; hybrid RSA + AES encryption over sockets; CFB vs GCM tamper test; RSA-PSS signatures | [Week 2](Week-02-Foundations-of-Network-Security/Week02_Foundations_of_Network_Security.ipynb) |
| 3 | Authentication and Access Control | Password strength meter with entropy; MD5 / SHA-256 / bcrypt; salt & pepper; TOTP 2FA; dictionary attack; full auth system with lockout | [Week 3](Week-03-Authentication-and-Access-Control/Week03_Authentication_and_Access_Control.ipynb) |
| 4 | Malicious Software | SHA-256 integrity baseline and change detection with restore; signature scanner; worm propagation model; layered monitoring prototype | [Week 4](Week-04-Malicious-Software/Week04_Malicious_Software.ipynb) |
| 5 | Web Security | Wapiti scan of my own Google Gruyere instance; findings mapped to the OWASP Top 10; manual XSS check | [Week 5](Week-05-Web-Security/Week05_Web_Security.ipynb) |
| 6 | Binary Analysis | Static triage of Procmon.exe: hashes and the avalanche effect, ASCII + UTF-16 strings, PE sections / entropy / imports, YARA rules, JSON triage report | [Week 6](Week-06-Binary-Analysis/Week06_Binary_Analysis.ipynb) |
| 7 | Penetration Testing | Passive recon (DNS / WHOIS / headers); threaded port scanner with banner grabbing on localhost; Nmap service scan; generated pen-test report | [Week 7](Week-07-Penetration-Testing/Week07_Penetration_Testing.ipynb) |
| 8 | Assessment feedback | Draft portfolio and mini-project review
| 9 | Generative AI Security | Local LLMs with Ollama; canary-based prompt injection tests; poisoning, inversion and extraction tests; 3-model comparison; input/output filter defence | [Week 9](Week-09-GenAI-Security/Week09_GenAI_Security.ipynb) |

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

Extra software needed for some weeks:
- **Week 5:** Wapiti, installed by the notebook (use WSL on Windows if needed)
- **Week 6:** Process Monitor from Microsoft Sysinternals
- **Week 7:** Nmap from nmap.org
- **Week 9:** the Ollama app from ollama.com

## Ethics statement

All testing was done only on systems I own or that are provided for security training:
- my own machine (`127.0.0.1`)
- my own Google Gruyere instance
- local LLMs
- benign, signed Microsoft binaries

Against public domains I only did passive lookups. The scanning code includes checks that stop it running against any other target.

## Repository hygiene

`.gitignore` excludes the RSA private key generated in Week 2 (`*.pem`) and other generated files. Private keys should never be committed to a public repository, even lab keys.

## References

- NIST SP 800-63B, *Digital Identity Guidelines: Authentication and Lifecycle Management* (Week 3)
- OWASP Top 10 (2021) (Weeks 5, 7)
- OWASP Top 10 for LLM Applications (2025) (Week 9)
- RFC 6238, *TOTP: Time-Based One-Time Password Algorithm* (Week 3)
- RFC 8017, *PKCS #1: RSA Cryptography Specifications v2.2* – OAEP and PSS (Week 2)
- Carlini, N. et al. (2021) "Extracting Training Data from Large Language Models", USENIX Security (Week 9)
- Computer Misuse Act 1990 (UK) (Weeks 5, 7)

## Overall reflection

Looking back across the weeks, the topics build on each other. Confidentiality in Week 2 led into authentication in Week 3, which led into detection in Weeks 4 and 6, then offensive testing in Weeks 5 and 7, and finally the new AI threats in Week 9. Each stage depends on the one before it — you can't detect what you haven't authenticated, and you can't test what you haven't built — and the AI material extends the same ideas into a new setting rather than replacing them. Several trade-offs recur throughout: security versus usability (bcrypt cost, filter strictness, lockouts), sensitivity versus false positives (signatures versus behaviour, scanners versus human review), and thoroughness versus realism (white box versus black box, deep scans versus CI/CD speed). What I'd do next is consolidate this into a small set of reusable checks — integrity monitoring, parameterised queries, scoped scanning, and layered LLM filters — and test them against a wider range of inputs, including a larger model and a proper red-team pass, to see which of these findings hold up beyond the lab.