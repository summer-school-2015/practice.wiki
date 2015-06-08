# Работа с background процессами
## Примеры Различных видов background процессов
##Готовый пример лежит в папке Services
### Функция симуляции бурной деятельности студента
<pre>
public static void doFakeWork() {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
</pre>
### Потоки Java
<pre>
public void startProgress(View view) {
        // do something long
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                for (int i = 0; i &lt;= 10; i++) {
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

### Async Tasks
<pre>
private class ProcessAsyncTask extends AsyncTask<String, Void, String> {
        @Override
        protected String doInBackground(String... words) {
            for (int i = 0; i &lt;= 10; i++) {
                progressAsync.setProgress(i);
                doFakeWork();
            }
            return "DONE";
        }

        @Override
        protected void onPostExecute(String result) {
            textAsync.setText(result);
        }
    }
public void startProgressAsync(View view) {
        textAsync.setText("Start");
        ProcessAsyncTask task = new ProcessAsyncTask();
        task.execute();
    }
</pre>

###IntentService Сервисы котоыре выполняются в background
Создаём сервис
<pre>
public class BackgroundService extends IntentService {

    public static final String RESULT = "result";
    public static final String NOTIFICATION = "com.practice.farmatholin.backgroundservices.service.receiver";
    /**
     * Creates an IntentService.  Invoked by your subclass's constructor.
     *
     * @param name Used to name the worker thread, important only for debugging.
     */
    public BackgroundService(String name) {
        super(name);
    }
    public BackgroundService() {
        super("BackgroundService");
    }

    @Override
    protected void onHandleIntent(Intent intent) {
        for (int i = 0; i &lt;= 10; i++) {
            MainActivity.doFakeWork();
        }
        publishResults("DONE");
    }

    private void publishResults(String result) {
        Intent intent = new Intent(NOTIFICATION);
        intent.putExtra(RESULT, result);
        sendBroadcast(intent);
    }
}
</pre>
Добовляем его в Android Manifest
<pre>
    &lt;application&gt;
      /////activity and other things
        &lt;service
            android:name=".BackgroundService"
            android:process=":my_process"
            &gt;
        &lt;/service&gt;
    &lt;/application&gt;
</pre>
Для него нужно зоздать Reciver
<pre>
private BroadcastReceiver receiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            Bundle bundle = intent.getExtras();
            if (bundle != null) {
                String string = bundle.getString(BackgroundService.RESULT);
                textService.setText(string);
            }
        }
    };
</pre>
Также при запуске активити нужно зарегистрировать reciver на сервис
<pre>
@Override
    protected void onResume() {
        super.onResume();
        registerReceiver(receiver, new IntentFilter(BackgroundService.NOTIFICATION));
    }
    @Override
    protected void onPause() {
        super.onPause();
        unregisterReceiver(receiver);
    }
</pre>
Ну и сам запуск
<pre>
public void startProgressService(View view) {
        Intent intent = new Intent(this, BackgroundService.class);
        startService(intent);
        textService.setText("Start");
    }
</pre>