# Работа с background процессами
## Примеры Различных видов background процессов
### Потоки Java
<pre>
public void startProgress(View view) {
        // do something long
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                for (int i = 0; i <= 10; i++) {
                    final int value = i;
                    doFakeWork();
                    progress.post(new Runnable() {
                        @Override
                        public void run() {
                            text.setText("Updating");
                            progress.setProgress(value);
                            if (value == 10) {
                                text.setText("DONE");
                            }
                        }
                    });
                }
            }
        };
        new Thread(runnable).start();
    }
</pre>