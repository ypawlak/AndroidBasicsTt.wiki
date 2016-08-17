# Android dla początkujących
## Przygotowanie
1. Instalacja Android Studio (http://developer.android.com/sdk/installing/index.html?pkg=studio.)
2. Podłączenie telefonu w trybie debugowania USB i dodanie urządzenia do Android Studio
3. Utworzenie pustego projektu.
(opis i/lub linki wkrótce)

## Podstawy

### Wyświetlanie tekstu
* W pliku activity_main.xml w miejsce istniejącego TextView dodaj następujący kod:

```xml
<TextView
        android:id="@+id/txtScreen"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_centerHorizontal="true"
        android:text="TEST"/>
```

*  Kolejno dodawaj następujące znaczniki. Czy potrafisz powiedzieć co zmieniło się po dodaniu każdego z nich?
```xml
<TextView
        (...)
        android:gravity="right|center_vertical"
        android:maxLength="16"
        android:padding="10dp"
        android:textAppearance="?android:attr/textAppearanceLarge"
        android:textSize="30sp"
        android:typeface="serif"/>
```

.dp, .sp, .px?  - [wyjaśnienie dla ciekawskich](http://stackoverflow.com/questions/2025282/what-is-the-difference-between-px-dp-dip-and-sp-on-android)

### Wyświetlanie przycisków i layoutowanie
* W pliku activity_main.xml poniżej istniejącego elementu TextView dodaj następujący kod:
```xml
        <Button
            android:layout_width="30dp"
            android:layout_height="match_parent"
            android:layout_weight="1"
            android:textSize="30sp"/>
```

* Do atrybutów przycisku dodaj tekst, który będzie się na nim wyświetlał oraz id, wg wzoru:
```xml
<Button
(...)
            android:id="@+id/btnOne"
            android:text="1"/>
```

* Dodaj analogiczne przyciski dla pozostałych cyfr

Uruchom aplikację i sprawdź efekt. Możemy zauważyć przyciski, które chcieliśmy, ale wygląd naszej aplikacji pozostawia wiele do życzenia. Aby poukładać przyciski i tekst w jakąś bardziej sensowną strukturę wizualną użyjemy Layoutów.

* Na początek ułóżmy wszystkie przyciski w jednej linii, za pomocą jednego elementu LinearLayout, w którym umieścimy przyciski:
```xml
<LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_weight="1">
        <Button
               (...)/>
        <Button
               (...)/>
         (...)
</LinearLayout>
```

* Żeby każdy przycisk był tej samej szerokości ustawmy im atrybut android:layout_width="0dp". Dzięki umieszczeniu przycisków w elemencie LinearLayout ich szerokość będzie autodopasowana.

* Kolejnym problemem jest to, że przyciski przesłaniają nam pole tekstowe. Aby temu zaradzić dodajmy do layoutu atrybut mówiący o tym, że wszystko co się w nim znajduje ma być umieszczone pod naszym polem tekstowym:
```xml
<LinearLayout
        (...)
        android:layout_below="@+id/txtScreen"
        (...)>
```

* Aplikacja nadal wygląda jednak źle, ponieważ przyciski są zbyt wąskie i zbyt długie. Należałoby podzielić je na rzędy. Czy można to zrobić za pomocą elementu(ów) LinearLayout?