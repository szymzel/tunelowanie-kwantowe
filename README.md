Wersja pythona - 3.13

Utworzenie wirtualnego środowiska: (na nowym komputerze trzeba)
python3 -m venv .venv

Instalacja pakietów po aktywacji:
pip install (pakiety)
albo lepiej:
pip install -r requirements.txt

Jesli chcesz zmienic requirements na podstawie nowych pakietow ktore zainstalowales:
pip freeze > requirements.txt

Aktywacja wirtualnego srodowiska:
source .venv/bin/activate

zeby sprawdzic jakie sa rzeczy zainstalowane:
pip list

zeby wylaczyc venv to usun ten terminal i zrob nowy albo
deactivate

