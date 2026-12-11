# LabNest (medbuy): ViewModele

Opis wszystkich ViewModeli w aplikacji (`app/src/main/java/com/medbuy/ui`). Stan na dziś: 5 ViewModeli.

| ViewModel | Plik | Ekran / użycie | Zależności |
|---|---|---|---|
| `AppViewModel` | `ui/AppViewModel.kt` | `MedBuyApp` (cała aplikacja) | `AppContainer` |
| `LoginViewModel` | `ui/auth/LoginViewModel.kt` | `LoginScreen` | `AuthRepository` |
| `RegisterViewModel` | `ui/auth/RegisterViewModel.kt` | `RegisterScreen` | `AuthRepository` |
| `ForgotPasswordViewModel` | `ui/auth/ForgotPasswordViewModel.kt` | `ForgotPasswordScreen` | `AuthRepository` |
| `HomeViewModel` | `ui/home/HomeViewModel.kt` | `HomeScreen` | `AuthRepository`, `CatalogRepository`, `CartRepository` |

## Wspólne zasady

- **Brak frameworka DI.** Każdy ViewModel ma w `companion object` własną `Factory` (`viewModelFactory { initializer { … } }`), która pobiera repozytoria z `appContainer`. Ekran tworzy go przez `viewModel(factory = XViewModel.Factory)`.
- **Stan jako `StateFlow`.** Ekrany zbierają go przez `collectAsStateWithLifecycle()`. ViewModele formularzy trzymają prywatny `MutableStateFlow<XUiState>` i wystawiają go jako `uiState` tylko do odczytu; zmiany idą przez `update { it.copy(…) }`.
- **Strumienie z bazy** (Room) zamieniane są na `StateFlow` przez `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), …)`: subskrypcja przetrwa obrót ekranu, a po 5 s bez obserwatorów jest zatrzymywana.
- **Błędy jako zasoby tekstowe.** Pola błędów to `@StringRes Int?` (np. `R.string.error_required`), więc ViewModel nie zależy od `Context`, a tekst wybiera UI.
- **Walidacja** jest w obiekcie `Validation` (`ui/auth/Validation.kt`):
  - `required`: pole nie może być puste;
  - `email`: niepuste i zgodne z `Patterns.EMAIL_ADDRESS`;
  - `phone`: 7–15 cyfr, dozwolone tylko cyfry i znaki `+ - ( )` oraz spacja;
  - `newPassword`: co najmniej 8 znaków (`MIN_PASSWORD_LENGTH`).
- **Ochrona przed podwójnym wysłaniem.** Akcje formularzy (`signIn`, `register`, `submit`) nic nie robią, gdy `isLoading == true`.
- **Nawigacja nie jest w ViewModelach.** Po udanym logowaniu lub rejestracji repozytorium zapisuje sesję w Room, `AppViewModel.session` się zmienia, a `MedBuyApp` sam przełącza graf nawigacji.

---

## AppViewModel

Stan globalny aplikacji: kto jest zalogowany (decyduje, czy pokazać ekrany logowania, czy główną nawigację) oraz licznik koszyka.

**Stan**

| Właściwość | Typ | Opis |
|---|---|---|
| `session` | `StateFlow<SessionState>` | `Loading` → `SignedOut` / `SignedIn(userId)`. Przed pierwszą emisją wywołuje `container.seedIfNeeded()` (wypełnia pustą bazę danymi startowymi). Używa `SharingStarted.Eagerly`, żeby sesja była znana od razu po starcie. |
| `cartCount` | `StateFlow<Int>` | Liczba pozycji w koszyku zalogowanego użytkownika (`CartRepository.lineCount`); `0`, gdy nikt nie jest zalogowany. Plakietka na zakładce Cart w `BottomNavBar`. |
| `currentUser` | `StateFlow<User?>` | Dane zalogowanego użytkownika; używane na tymczasowym ekranie konta. |

`SessionState` to `sealed interface`: `Loading`, `SignedOut`, `SignedIn(userId: Long)`.

**Akcje**

- `signOut()`: usuwa sesję (`AuthRepository.signOut()`); `session` przechodzi w `SignedOut` i aplikacja wraca do logowania.

---

## LoginViewModel

Ekran logowania (e-mail + hasło).

**`LoginUiState`**

| Pole | Typ | Opis |
|---|---|---|
| `email`, `password` | `String` | Wartości pól. |
| `emailError`, `passwordError` | `@StringRes Int?` | Błąd walidacji pola. |
| `formError` | `@StringRes Int?` | Błąd całego formularza: `error_invalid_credentials` (zły e-mail lub hasło) albo `error_generic`. |
| `isLoading` | `Boolean` | Trwa logowanie. |

**Akcje**

- `onEmailChange(value)`, `onPasswordChange(value)`: aktualizują pole i czyszczą jego błąd oraz `formError`.
- `signIn()`: waliduje (`Validation.email`, `Validation.required` dla hasła). Jeśli jest błąd, pokazuje go i kończy. W przeciwnym razie ustawia `isLoading` i wywołuje `AuthRepository.signIn`. `InvalidCredentialsException` → `error_invalid_credentials`, inny wyjątek → `error_generic`. Przy sukcesie nic więcej nie robi: nawigacją steruje zmiana sesji.

---

## RegisterViewModel

Ekran rejestracji z sześcioma polami.

**Pola** (`enum class RegisterField`): `FirstName`, `LastName`, `Email`, `Phone`, `Password`, `ConfirmPassword`.

**`RegisterUiState`**

| Pole | Typ | Opis |
|---|---|---|
| `values` | `Map<RegisterField, String>` | Wartości wszystkich pól (na start puste). Odczyt: `value(field)`. |
| `errors` | `Map<RegisterField, Int>` | Błędy pól (zasoby tekstowe). |
| `formError` | `@StringRes Int?` | Błąd ogólny (`error_generic`). |
| `isLoading` | `Boolean` | Trwa rejestracja. |

Stan oparty na mapie pozwala obsłużyć wszystkie pola jedną funkcją zamiast sześciu osobnych.

**Akcje**

- `onValueChange(field, value)`: aktualizuje pole, usuwa jego błąd i `formError`.
- `register()`: waliduje wszystkie pola naraz:
  - imię, nazwisko: `required`;
  - e-mail: `email`; telefon: `phone`; hasło: `newPassword`;
  - potwierdzenie hasła: puste → `error_required`, różne od hasła → `error_password_mismatch`.

  Jeśli walidacja przejdzie, wywołuje `AuthRepository.register(RegistrationData(…))`. Repozytorium zapisuje użytkownika z hasłem jako hash PBKDF2 i od razu otwiera sesję. `EmailTakenException` → błąd przy polu e-mail (`error_email_taken`), inny wyjątek → `error_generic`.

---

## ForgotPasswordViewModel

Ekran resetu hasła. Backendu nie ma, więc żaden e-mail nie jest wysyłany.

**`ForgotPasswordUiState`**

| Pole | Typ | Opis |
|---|---|---|
| `email` | `String` | Wartość pola. |
| `emailError` | `@StringRes Int?` | Błąd walidacji. |
| `isLoading` | `Boolean` | Trwa wysyłanie. |
| `sentTo` | `String?` | Adres, którego dotyczy potwierdzenie; `null`, dopóki formularz nie zostanie wysłany. |

**Akcje**

- `onEmailChange(value)`: aktualizuje pole, czyści błąd i `sentTo` (potwierdzenie znika po edycji).
- `submit()`: waliduje e-mail, wywołuje `AuthRepository.requestPasswordReset` i ustawia `sentTo`. Komunikat jest taki sam niezależnie od tego, czy konto istnieje, żeby formularzem nie dało się sprawdzać, które adresy są zarejestrowane.

---

## HomeViewModel

Ekran główny: powitanie użytkownika, kategorie i polecane produkty.

**`HomeUiState`**

| Pole | Typ | Opis |
|---|---|---|
| `user` | `User?` | Zalogowany użytkownik (np. imię w powitaniu). |
| `categories` | `List<Category>` | `CatalogRepository.featuredCategories`. |
| `featuredProducts` | `List<Product>` | `CatalogRepository.featuredProducts`. |

Stan powstaje przez `combine` trzech strumieni z Room, więc odświeża się sam, gdy zmienią się dane w bazie.

**Zdarzenia jednorazowe**

- `addedToCart: Flow<Product>`: oparty na `Channel` (a nie na stanie), żeby snackbar „Added to cart” pokazał się raz i nie wracał po obrocie ekranu. `HomeScreen` zbiera go w `LaunchedEffect`.

**Akcje**

- `addToCart(product)`: dodaje 1 sztukę produktu do koszyka (`CartRepository.add`) i wysyła zdarzenie `addedToCart`. Licznik na zakładce Cart aktualizuje się sam przez `AppViewModel.cartCount`.

> Uwaga: `CartRepository.add` po cichu nic nie robi, gdy nie ma sesji, a zdarzenie i tak zostaje wysłane. W praktyce się to nie zdarza, bo ekran główny jest dostępny tylko po zalogowaniu.

---

## Planowane ViewModele

 będą potrzebne m.in.: katalog kategorii z wyszukiwaniem i filtrami, karta produktu, koszyk, kroki zamówienia (adres → dostawa i płatność → podsumowanie), konto użytkownika oraz historia zamówień. Obecnie konto obsługuje tymczasowo `AppViewModel` (`currentUser` + `signOut`).
