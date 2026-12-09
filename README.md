# Ex.No:3 Develop a simple application to play and control the audio file in android studio.


## AIM:

To develop a simple application, to play and control the audio file and to perfrom the start,pause and stop opeartion in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Artic Fox)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as audiofile and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml and create start,pause and stop button.

Step 6: Display message give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to play and control the audio file”.
Developed by: Naveen Kumar V
Registeration Number :212223220068
*/
```
### MainActivity.java
```
package com.example.ex3;

import android.content.Context;
import android.media.AudioManager;
import android.media.MediaPlayer;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;
import android.util.Log;
import android.widget.SeekBar;
import android.widget.TextView;
import android.widget.Toast;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

import com.google.android.material.button.MaterialButton;
import com.google.android.material.floatingactionbutton.FloatingActionButton;

import java.util.Locale;

public class MainActivity extends AppCompatActivity {

    private MediaPlayer mediaPlayer;
    private AudioManager audioManager;

    private FloatingActionButton btnPlayPause;
    private MaterialButton btnStop;
    private MaterialButton btnRewind;
    private MaterialButton btnForward;

    private SeekBar seekBarProgress;
    private SeekBar seekBarVolume;

    private TextView tvCurrentTime;
    private TextView tvTotalDuration;
    private TextView tvStatus;

    private final Handler handler = new Handler(Looper.getMainLooper());
    private boolean isUserSeeking = false;

    private final Runnable updateProgressRunnable = new Runnable() {
        @Override
        public void run() {
            if (mediaPlayer != null && mediaPlayer.isPlaying() && !isUserSeeking) {
                int currentPosition = mediaPlayer.getCurrentPosition();
                seekBarProgress.setProgress(currentPosition);
                tvCurrentTime.setText(formatTime(currentPosition));
                handler.postDelayed(this, 200);
            }
        }
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EdgeToEdge.enable(this);
        setContentView(R.layout.activity_main);

        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        initViews();
        initMediaPlayer();
        initVolumeControl();
        setupListeners();
    }

    private void initViews() {
        btnPlayPause = findViewById(R.id.btnPlayPause);
        btnStop = findViewById(R.id.btnStop);
        btnRewind = findViewById(R.id.btnRewind);
        btnForward = findViewById(R.id.btnForward);

        seekBarProgress = findViewById(R.id.seekBarProgress);
        seekBarVolume = findViewById(R.id.seekBarVolume);

        tvCurrentTime = findViewById(R.id.tvCurrentTime);
        tvTotalDuration = findViewById(R.id.tvTotalDuration);
        tvStatus = findViewById(R.id.tvStatus);
    }

    private void initMediaPlayer() {
        try {
            mediaPlayer = MediaPlayer.create(this, R.raw.sample_audio);
            if (mediaPlayer != null) {
                int duration = mediaPlayer.getDuration();
                seekBarProgress.setMax(duration);
                tvTotalDuration.setText(formatTime(duration));
                tvCurrentTime.setText(formatTime(0));

                mediaPlayer.setOnCompletionListener(mp -> {
                    btnPlayPause.setImageResource(R.drawable.ic_play);
                    tvStatus.setText(R.string.status_stopped);
                    tvStatus.setTextColor(ContextCompat.getColor(MainActivity.this, R.color.status_stopped));
                    seekBarProgress.setProgress(0);
                    tvCurrentTime.setText(formatTime(0));
                    handler.removeCallbacks(updateProgressRunnable);
                });
            }
        } catch (Exception e) {
            Log.e("MainActivity", "Error initializing audio player", e);
            Toast.makeText(this, "Error initializing audio player", Toast.LENGTH_SHORT).show();
        }
    }

    private void initVolumeControl() {
        audioManager = (AudioManager) getSystemService(Context.AUDIO_SERVICE);
        if (audioManager != null) {
            int maxVolume = audioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC);
            int currentVolume = audioManager.getStreamVolume(AudioManager.STREAM_MUSIC);

            seekBarVolume.setMax(maxVolume);
            seekBarVolume.setProgress(currentVolume);

            seekBarVolume.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
                @Override
                public void onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) {
                    if (fromUser && audioManager != null) {
                        audioManager.setStreamVolume(AudioManager.STREAM_MUSIC, progress, 0);
                    }
                }

                @Override
                public void onStartTrackingTouch(SeekBar seekBar) {}

                @Override
                public void onStopTrackingTouch(SeekBar seekBar) {}
            });
        }
    }

    private void setupListeners() {
        btnPlayPause.setOnClickListener(v -> togglePlayPause());
        btnStop.setOnClickListener(v -> stopAudio());
        btnRewind.setOnClickListener(v -> rewindAudio(5000));
        btnForward.setOnClickListener(v -> forwardAudio(5000));

        seekBarProgress.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
            @Override
            public void onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) {
                if (fromUser) {
                    tvCurrentTime.setText(formatTime(progress));
                }
            }

            @Override
            public void onStartTrackingTouch(SeekBar seekBar) {
                isUserSeeking = true;
            }

            @Override
            public void onStopTrackingTouch(SeekBar seekBar) {
                isUserSeeking = false;
                if (mediaPlayer != null) {
                    mediaPlayer.seekTo(seekBar.getProgress());
                    if (mediaPlayer.isPlaying()) {
                        handler.post(updateProgressRunnable);
                    }
                }
            }
        });
    }

    private void togglePlayPause() {
        if (mediaPlayer == null) {
            initMediaPlayer();
        }

        if (mediaPlayer != null) {
            if (mediaPlayer.isPlaying()) {
                mediaPlayer.pause();
                btnPlayPause.setImageResource(R.drawable.ic_play);
                tvStatus.setText(R.string.status_paused);
                tvStatus.setTextColor(ContextCompat.getColor(this, R.color.status_paused));
                handler.removeCallbacks(updateProgressRunnable);
            } else {
                mediaPlayer.start();
                btnPlayPause.setImageResource(R.drawable.ic_pause);
                tvStatus.setText(R.string.status_playing);
                tvStatus.setTextColor(ContextCompat.getColor(this, R.color.status_playing));
                handler.post(updateProgressRunnable);
            }
        }
    }

    private void stopAudio() {
        if (mediaPlayer != null) {
            if (mediaPlayer.isPlaying()) {
                mediaPlayer.stop();
            }
            handler.removeCallbacks(updateProgressRunnable);

            // Re-create MediaPlayer so it can be played again seamlessly
            mediaPlayer.release();
            mediaPlayer = null;
            initMediaPlayer();

            btnPlayPause.setImageResource(R.drawable.ic_play);
            tvStatus.setText(R.string.status_stopped);
            tvStatus.setTextColor(ContextCompat.getColor(this, R.color.status_stopped));
            seekBarProgress.setProgress(0);
            tvCurrentTime.setText(formatTime(0));
        }
    }

    private void rewindAudio(int milliseconds) {
        if (mediaPlayer != null) {
            int currentPosition = mediaPlayer.getCurrentPosition();
            int targetPosition = Math.max(0, currentPosition - milliseconds);
            mediaPlayer.seekTo(targetPosition);
            seekBarProgress.setProgress(targetPosition);
            tvCurrentTime.setText(formatTime(targetPosition));
        }
    }

    private void forwardAudio(int milliseconds) {
        if (mediaPlayer != null) {
            int currentPosition = mediaPlayer.getCurrentPosition();
            int duration = mediaPlayer.getDuration();
            int targetPosition = Math.min(duration, currentPosition + milliseconds);
            mediaPlayer.seekTo(targetPosition);
            seekBarProgress.setProgress(targetPosition);
            tvCurrentTime.setText(formatTime(targetPosition));
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        // Optional: pause audio when app goes to background
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        handler.removeCallbacks(updateProgressRunnable);
        if (mediaPlayer != null) {
            mediaPlayer.release();
            mediaPlayer = null;
        }
    }

    private String formatTime(int ms) {
        int seconds = (ms / 1000) % 60;
        int minutes = (ms / (1000 * 60)) % 60;
        return String.format(Locale.getDefault(), "%02d:%02d", minutes, seconds);
    }
}

```
### activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F8F9FA"
    android:padding="20dp"
    tools:context=".MainActivity">

    <!-- Header Title -->
    <TextView
        android:id="@+id/tvHeaderTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="@string/app_name"
        android:textColor="@color/purple_700"
        android:textSize="26sp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <!-- Album Art / Music Icon Card -->
    <com.google.android.material.card.MaterialCardView
        android:id="@+id/cardAlbumArt"
        android:layout_width="160dp"
        android:layout_height="160dp"
        android:layout_marginTop="24dp"
        app:cardBackgroundColor="@color/purple_light"
        app:cardCornerRadius="80dp"
        app:cardElevation="6dp"
        app:strokeWidth="0dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvHeaderTitle">

        <ImageView
            android:id="@+id/ivAlbumArt"
            android:layout_width="90dp"
            android:layout_height="90dp"
            android:layout_gravity="center"
            android:contentDescription="@string/track_title"
            android:src="@drawable/ic_music" />
    </com.google.android.material.card.MaterialCardView>

    <!-- Track Title -->
    <TextView
        android:id="@+id/tvTrackTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"
        android:text="@string/track_title"
        android:textColor="#1C1B1F"
        android:textSize="20sp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/cardAlbumArt" />

    <!-- Track Subtitle -->
    <TextView
        android:id="@+id/tvTrackSubtitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:text="@string/track_subtitle"
        android:textColor="#49454F"
        android:textSize="14sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvTrackTitle" />

    <!-- Playback Status -->
    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="12dp"
        android:paddingHorizontal="16dp"
        android:paddingVertical="6dp"
        android:text="@string/status_stopped"
        android:textColor="@color/status_stopped"
        android:textSize="14sp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvTrackSubtitle" />

    <!-- Progress SeekBar -->
    <SeekBar
        android:id="@+id/seekBarProgress"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:maxHeight="6dp"
        android:progressTint="@color/purple_500"
        android:thumbTint="@color/purple_700"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvStatus" />

    <!-- Current Time -->
    <TextView
        android:id="@+id/tvCurrentTime"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:text="@string/time_initial"
        android:textColor="#49454F"
        android:textSize="12sp"
        app:layout_constraintStart_toStartOf="@id/seekBarProgress"
        app:layout_constraintTop_toBottomOf="@id/seekBarProgress" />

    <!-- Total Duration -->
    <TextView
        android:id="@+id/tvTotalDuration"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:text="@string/time_initial"
        android:textColor="#49454F"
        android:textSize="12sp"
        app:layout_constraintEnd_toEndOf="@id/seekBarProgress"
        app:layout_constraintTop_toBottomOf="@id/seekBarProgress" />

    <!-- Playback Controls Layout -->
    <LinearLayout
        android:id="@+id/layoutControls"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:gravity="center"
        android:orientation="horizontal"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvCurrentTime">

        <!-- Rewind Button -->
        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnRewind"
            style="@style/Widget.Material3.Button.OutlinedButton.Icon"
            android:layout_width="56dp"
            android:layout_height="56dp"
            android:layout_marginEnd="12dp"
            android:contentDescription="@string/rewind"
            android:insetLeft="0dp"
            android:insetTop="0dp"
            android:insetRight="0dp"
            android:insetBottom="0dp"
            app:cornerRadius="28dp"
            app:icon="@drawable/ic_rewind"
            app:iconGravity="textStart"
            app:iconPadding="0dp"
            app:iconTint="@color/purple_500"
            app:strokeColor="@color/purple_500" />

        <!-- Stop Button -->
        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnStop"
            style="@style/Widget.Material3.Button.OutlinedButton.Icon"
            android:layout_width="56dp"
            android:layout_height="56dp"
            android:layout_marginEnd="16dp"
            android:contentDescription="@string/stop"
            android:insetLeft="0dp"
            android:insetTop="0dp"
            android:insetRight="0dp"
            android:insetBottom="0dp"
            app:cornerRadius="28dp"
            app:icon="@drawable/ic_stop"
            app:iconGravity="textStart"
            app:iconPadding="0dp"
            app:iconTint="@color/purple_500"
            app:strokeColor="@color/purple_500" />

        <!-- Play/Pause Main FAB Button -->
        <com.google.android.material.floatingactionbutton.FloatingActionButton
            android:id="@+id/btnPlayPause"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginEnd="16dp"
            android:contentDescription="@string/play_pause"
            android:src="@drawable/ic_play"
            app:backgroundTint="@color/purple_500"
            app:fabSize="normal"
            app:tint="@color/white" />

        <!-- Forward Button -->
        <com.google.android.material.button.MaterialButton
            android:id="@+id/btnForward"
            style="@style/Widget.Material3.Button.OutlinedButton.Icon"
            android:layout_width="56dp"
            android:layout_height="56dp"
            android:contentDescription="@string/forward"
            android:insetLeft="0dp"
            android:insetTop="0dp"
            android:insetRight="0dp"
            android:insetBottom="0dp"
            app:cornerRadius="28dp"
            app:icon="@drawable/ic_forward"
            app:iconGravity="textStart"
            app:iconPadding="0dp"
            app:iconTint="@color/purple_500"
            app:strokeColor="@color/purple_500" />
    </LinearLayout>

    <!-- Volume Control Row -->
    <LinearLayout
        android:id="@+id/layoutVolume"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="28dp"
        android:gravity="center_vertical"
        android:orientation="horizontal"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/layoutControls">

        <ImageView
            android:id="@+id/ivVolume"
            android:layout_width="28dp"
            android:layout_height="28dp"
            android:contentDescription="@string/volume_description"
            android:src="@drawable/ic_volume" />

        <SeekBar
            android:id="@+id/seekBarVolume"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:max="100"
            android:progress="70"
            android:progressTint="@color/purple_500"
            android:thumbTint="@color/purple_700" />
    </LinearLayout>

</androidx.constraintlayout.widget.ConstraintLayout>

```



## OUTPUT

<img width="540" height="1145" alt="WhatsApp Image 2026-12-09 at 5 39 03 PM" src="https://github.com/user-attachments/assets/ee7328bf-2f5d-4518-8644-64f9f9e40f0a" />


## RESULT
   Thus a simple application, to play and control the audio file and to perfrom the start,pause and stop opeartion in Android Studio is developed and executed successfully.
