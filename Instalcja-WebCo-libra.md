    1. Przechodzimy do SQL Management Studio
        1.1. Logujemy się jako „sa” lub inny użytkownik mogący dodawać użytkowników i nadawać im prawa
        1.2. Przechodzimy do „Security”
            1.2.1. Klikamy prawym przyciskiem myszy na „Logins” i wybieramy „New Login…”
                1.2.1.1. Wpisujemy nazwę (np. WebColiber)
                1.2.1.2. Zaznaczamy „SQL Server authentication”
                1.2.1.3. Wpisujemy wybrane przez nas hasło dwukrotnie
                1.2.1.4. Odznaczamy „Enforce password policy”
                1.2.1.5. Przechodzimy na zakładkę „User mapping”
                    1.2.1.5.1. Przy naszych bazach („coliber” i „wypozyczalnia”) zaznaczamy „Map”
                    1.2.1.5.2. Dla obu baz wpisujemy w „Default schema” „dbo” i nadajemy prawo „db_owner”
                1.2.1.6. Zatwierdzamy OK
    2. Należy skopiować folder z WebColibrem do katalogu IIS (domyślnie: C:\\inetpub\\wwwroot).
    3. W IIS utworzyć pulę aplikacji WebColiber:
        3.1. Włączamy IIS
        3.2. Przechodzimy do „Pule aplikacji” dla naszego serwera
            3.2.1. Klikamy prawym przyciskiem myszy „Nowy”->”Pula aplikacji”
            3.2.2. Wpisujemy nazwę „WebColiber”, wybieramy „Użyj ustawień domyślnych dla nowej puli aplikacji”
            3.2.3. Zatwierdzamy OK
            3.2.4. Klikamy na naszą pulę prawym przyciskiem myszy i wybieramy „Właściwości
            3.2.5. Przechodzimy na kartę „Tożsamość” i ustawiamy tożsamość na „Usługa sieciowa”
            3.2.6. Zatwierdzamy OK
    4. W IIS wchodzimy w „Witryny” a następnie „Default Web Site” („Domyślna witryna sieci Web”)
        4.1. Klikamy prawym przyciskiem myszy na katalog z nazwą naszego WebColibra
        4.2. Wybieramy „Właściwości”
            4.2.1. W sekcji „Ustawienia aplikacji” klikamy „Utwórz”, „Uprawienia wykonywania” na „Tylko skrypty”, a poniżej wybieramy naszą pulę aplikacji
            4.2.2. Przechodzimy na kartę „Dokumenty” i jeżeli „Włącz domyślną stronę zawartości” jest odznaczone, to zaznaczamy. Dodajmy również „Default.aspx” jeżeli nie ma takiego wpisu.
            4.2.3. Na karcie „ASP.NET” zmieniamy „ASP.NET version” na „4.*”
            4.2.4. Klikamy „Edytuj konfigurację”
                4.2.4.1. Edytujemy wartości dla „Coliber”:
                    4.2.4.1.1. DataSource – nazwa serwera SQL i instancja
                    4.2.4.1.2. Database – baza danych („coliber”)
                    4.2.4.1.3. User Id – nazwa użytkownika bazy danych („WebColiber”)
                    4.2.4.1.4. Password – hasło użytkownika bazy danych
                4.2.4.2. Edytujemy wartości dla „Coliber”:
                    4.2.4.2.1. DataSource – nazwa serwera SQL i instancja
                    4.2.4.2.2. Database – baza danych („wypozyczalnia”)
                    4.2.4.2.3. User Id – nazwa użytkownika bazy danych („WebColiber”)
                    4.2.4.2.4. Password – hasło użytkownika bazy danych
            4.2.5. Zatwierdzamy OK
            4.2.6. Przechodzimy na kartę „Zabezpieczenia katalogów” i w sekcji „Uwierzytelnienia i kontrola dostępu” klikamy „Edytuj”
                4.2.6.1. Zaznaczamy „Włącz dostęp anonimowy”
            4.2.7. Zatwierdzamy OK
        4.3. Zatwierdzamy OK
    5. Włączamy przeglądarkę i wpisujemy adres:
        5.1. <nazwa_naszego_serwera>/<nazwa_naszej aplikacji>