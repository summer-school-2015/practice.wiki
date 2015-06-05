## Основные темы

* Архитектура Android
* Особенности разработки для мобильных устройств
  * GUI
  * Безопасность
  * Ограниченность ресурсов
* Структура проекта Android
* Менеджер ресурсов R
* Менеджеры компоновок (Layout Managers) 
* Обработка событий

## Материалы для изучения

* Hello world Android https://developer.android.com/training/basics/firstapp/index.html 
* Пример:

<pre>
package com.example.myapp;

import android.app.Activity;
import android.graphics.Color;
import android.os.Bundle;
import android.view.View;
import android.widget.Toast;
import android.widget.Button;

public class MyActivity extends Activity implements View.OnClickListener {

    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);

        Button button = (Button)findViewById(R.id.button);
        button.setOnClickListener(this);
    }

    public void onClick(View v) {

           if( v instanceof Button) {
               Button button = (Button)v;

               int clicks = Integer.parseInt(button.getText().toString());
               clicks++;

               button.setText(String.valueOf(clicks));

               if(clicks%10 == 0)
                   button.setBackgroundColor(Color.RED);
               else
                   button.setBackgroundColor(Color.GREEN);
            }
        }
}
</pre>

## Задание

**Скачать и установить Android SDK https://developer.android.com/sdk/installing/index.html**

Разработать приложение, отображающее на экране 3 кнопки и текстовое поле под ними. Каждая из кнопок отображает количество нажатий на нее (см. пример выше). Если сумма чисел на кнопках является простым числом, то кнопки окрашиваются в синий цвет. В противном случае кнопки имеют зеленый цвет. Поле под кнопками отображает количество простых чисел сгенерированных нажатиями.

## Усложненное задание

Игра "три в ряд (крестики нолики)" на поле 4x4.

