# Volta la carta

Blog personale di Luca Fornasari.

## Anteprima locale

È necessario Ruby 4.0 e Bundler. Dalla cartella del repository, installa le dipendenze e avvia il server Jekyll:

```powershell
bundle install
bundle exec jekyll serve
```

Apri <http://127.0.0.1:4000/> nel browser. Il server rigenera il sito quando modifichi i contenuti; interrompilo con `Ctrl+C`.

Per generare soltanto i file statici in `_site`, senza avviare il server:

```powershell
bundle exec jekyll build
```
