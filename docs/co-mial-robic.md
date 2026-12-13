# Co miał robić minutnik

## Co robi

1. Program pozwala ustawić długość pracy i przerwy w minutach.
2. Program pokazuje pozostały czas w formacie `mm:ss` oraz informuje, czy trwa praca, czy przerwa.
3. Program pozwala uruchomić, wstrzymać i wznowić odliczanie jednym przyciskiem.
4. Program rozpoczyna przerwę automatycznie po zakończeniu odliczania pracy.
5. Program zwiększa licznik po zakończeniu odliczania pracy i pokazuje wpisy ukończonej pracy na liście historii.
6. Program po zakończeniu przerwy zatrzymuje odliczanie i przygotowuje czas pracy do następnego uruchomienia.
7. Program pozwala zresetować odliczanie do fazy pracy.

## Czego nie robi

- Program nie zapisuje ustawień, licznika ani historii po zamknięciu.
- Program nie odtwarza dźwięku po zakończeniu pracy ani przerwy.
- Program nie uruchamia automatycznie kolejnej fazy pracy po zakończeniu przerwy.

## Po czym poznam

1. Kiedy uruchomię program bez zmiany ustawień, to zobaczę `25:00` i licznik `0`.
2. Kiedy ustawię krótką długość pracy i uruchomię odliczanie, to czas zacznie maleć, a po naciśnięciu pauzy zatrzyma się do wznowienia.
3. Kiedy skończy się odliczanie pracy, to bez klikania rozpocznie się przerwa, a licznik zwiększy się o jeden.
4. Kiedy skończy się odliczanie przerwy, to minutnik zatrzyma się i przygotuje ustawiony czas pracy.
5. Kiedy nacisnę reset w trakcie przerwy, to minutnik wróci do fazy pracy, a licznik pozostanie bez zmian.

## Do ustalenia

- Czy reset powinien zerować licznik cykli?
- Czy cykl jest ukończony po pracy, czy dopiero po przerwie?
- Czy po zakończeniu przerwy kolejna faza pracy powinna rozpoczynać się automatycznie?
