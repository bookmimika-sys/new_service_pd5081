# Pierwsza diagnoza - asystent lekarza pierwszego kontaktu

**Dominika Wojtanowska pd5081**

Program wspiera wstępną diagnostykę, zadając pytania oparte na drzewie decyzyjnym, a następnie - po ustaleniu rozpoznania - dobiera właściwego specjalistę.

<h3> Instrukcje </h3>

<h4>Jak pobrać repozytorium?</h4>

By pobrać repozytorium należy uzyć komendy `git clone <ścieżka></ścieżka>` wraz ze ścieżką repozytorium (można ją skopiować po przyciśnięciu zielonego znacznika "<> code").

<h4>Jak nawigować pomiędzy gałęziami?</h4>

By skutecznie nawigować pomiędzy gałęziami wykorzystujemy komendę `git branch <nazwa gałęzi>`.
  
<h3>Pliki </h3>

W projekcie zostału utworzone następujące pliki:
1. *opis usługi.txt* - plik zawiera krótki opis usługi i korzyści dla pacjentów
2. *plan wdrożenia.txt* - plik zawiera plan wdrożenia aplikacji
3. *ryzyka.txt* - plik zawiera potecjalne ryzyka na które może napotkać się aplikacja w trakcie wdrażania
4. *kampania_marketingowa.txt* - plik zawira pomysły na kampanie marketingową aplikacji wraz z terminarzem
5. *ankieta_pacjentów.txt* - plik zawiera ankietę ktorą podzielimy się z pacjentami

Oprócz tego w repozytorium lokalnym znalazły sie pliki:
1. *.gitignore* - plik służy usunięciu ze śledzenia właśnych notatek (pliku *moje_notatki.txt")
2. *.gitkeep* - plik służy wymuszeniu śledzenia folderu images
3. *.gitattributes* - plik który pozwala traktować logo jako pik binarny
4. *images/logo.png* - logo w formacie png (nie zostało scommitowane, gdyż nie widziałam takiego polecenia)
5. *moje_notatki.txt* - prywatne notatki wyłączone ze śledzenia

<h3>Użyte komendy</h3>

W projekcie zastosowane zostały następujące komendy:
1. `git init` - by stworzyć repozytorium
2. `git add` - do tworzenia plików
3. `git commit` - do tworzenia zmian
4. `git branch` - do stworzenia gałęzi marketingowej
5. `git checkout` - do przełączenia się między gałęziami
6. `git merge` - do scalenia gałęzi
7. `git tag` - do tworzenia taga
8. `git remote add origin` - do połaczenia z repo zdalnym
9. `git push` - do wypchnięcia zmian i tagu na repo zdalne


<h3>Problemy</h3>

1.  Wraz z użyciem komendy `git merge marketing -m "Scalono gałąź marketing z główną gałęzią"` nie został stworzony commit scalający. Nie było konfliktów i zmian więc git zignorował polecenie: *no commit created; -m option ignored*

