# Polish for Japanese Learners Dashboard — GitHub + Firebase

Aplikacja do nauki polskiego dla Japończyków, A1–C1.
- Gość: tylko A1, bez Panelu Nauczyciela.
- Uczeń (logowanie Google / e-mail): A1–C1, bez Panelu Nauczyciela.
- Nauczyciel (rola w Firestore): wszystko + Panel Nauczyciela, zestawy i sesje PIN/QR, wyniki uczniów.

## Uruchomienie krok po kroku

### 1. Projekt Firebase
1. https://console.firebase.google.com → **Add project** (np. `polish-for-japanese`; Google Analytics można wyłączyć).
2. **Build → Authentication → Get started → Sign-in method**: włącz **Google** (wybierz e-mail wsparcia), **Email/Password** oraz **Anonymous**.
3. **Authentication → Settings → Authorized domains → Add domain**: `dariuszt007.github.io`.
4. **Build → Firestore Database → Create database → Production mode** → lokalizacja np. `asia-northeast1` (Tokio) → Enable.
5. Firestore → zakładka **Rules**: wklej całą treść pliku `firestore.rules` → **Publish**.
6. **Project settings** (zębatka) → **Your apps** → **Web `</>`** → zarejestruj aplikację → skopiuj obiekt `firebaseConfig`.

### 2. Konfiguracja w aplikacji
W pliku `index.html` znajdź oznaczone miejsce na górze głównego skryptu:

```js
const FIREBASE_CONFIG = null;
```

i zastąp `null` skopiowanym obiektem `firebaseConfig`. Zapisz plik.
**Wklej konfigurację przed udostępnieniem linku uczniom** — dopóki config jest `null`,
aplikacja działa w trybie podglądu i każdy widzi przyciski „Podgląd jako uczeń/nauczyciel”.

### 3. Rola nauczyciela (dla siebie)
Firestore → **Start collection**:
- Collection ID: `teachers`
- Document ID: Twój adres Gmail małymi literami, np. `dariusz.warsaw@gmail.com`
- Pole: `role` (typ string) = `teacher`
- **Save**

Zaloguj się w aplikacji tym kontem Google — Panel Nauczyciela się pojawi.
Kolejny nauczyciel = kolejny dokument `teachers/inny.adres@gmail.com` z `role = teacher`.
Odebranie roli = usunięcie dokumentu. Adres musi być dokładnie adresem konta Google, małymi literami.

### 4. GitHub Pages
1. Utwórz repo, np. `polish-for-japanese`.
2. Wgraj `index.html` do katalogu głównego repo (opcjonalnie też `firestore.rules` i ten README).
3. **Settings → Pages → Deploy from a branch → main / (root)**.
4. Adres strony: `https://dariuszt007.github.io/polish-for-japanese/`
   QR nauczyciela sam użyje tego adresu; uczeń po skanie wpisuje tylko nick.

### 5. Test końcowy
- Jako gość widać tylko A1, A2–C1 zablokowane, brak Panelu Nauczyciela.
- Logowanie Google Twoim kontem (z rolą nauczyciela) pokazuje Panel Nauczyciela.
- Inne konto Google = uczeń A1–C1 bez panelu.
- Skan QR telefonem otwiera aplikację i pyta tylko o nick.
- Postęp/XP/streak/SRS po zalogowaniu na innym urządzeniu wracają z Firestore.

## Uwaga o blokadzie gościa
Treść lekcji jest w kodzie strony, więc blokada A2–C1 dla gościa działa w interfejsie.
Zdeterminowana osoba mogłaby podejrzeć źródło strony. Prawdziwa ochrona treści
wymagałaby przeniesienia lekcji A2–C1 do Firestore z regułą tylko dla zalogowanych.
