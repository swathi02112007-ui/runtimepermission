# Ex.No:6 Create a simple application to request storage and camera permission at RunTime using android studio.


## AIM:

To develop a simple application for RunTime Permission in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as runtimepermission and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of runtimepermission in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of runtimepermission in android mobile devices”.
Developed by: SWATHI P N
Registeration Number : 212225230279
*/
```

## activity_java.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Permissions Status"
        android:textSize="18sp"
        android:textStyle="bold"
        android:layout_marginBottom="30dp" />

    <Button
        android:id="@+id/btnRequest"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Request Permissions"
        android:textSize="16sp" />

</LinearLayout>

```

## MainActivity.java:

```
package com.example.runtimepermissiondemo;

import android.Manifest;
import android.content.pm.PackageManager;
import android.graphics.Color;
import android.os.Build;
import android.os.Bundle;
import android.text.SpannableString;
import android.text.Spanned;
import android.text.style.ForegroundColorSpan;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity {

    private static final int PERMISSION_REQUEST_CODE = 100;

    TextView tvStatus;
    Button btnRequest;

    String[] permissions;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);
        btnRequest = findViewById(R.id.btnRequest);

        if (Build.VERSION.SDK_INT >= 33) {
            permissions = new String[]{
                    Manifest.permission.CAMERA,
                    Manifest.permission.READ_MEDIA_IMAGES
            };
        } else if (Build.VERSION.SDK_INT >= 29) {
            permissions = new String[]{
                    Manifest.permission.CAMERA,
                    Manifest.permission.READ_EXTERNAL_STORAGE
            };
        } else {
            permissions = new String[]{
                    Manifest.permission.CAMERA,
                    Manifest.permission.READ_EXTERNAL_STORAGE,
                    Manifest.permission.WRITE_EXTERNAL_STORAGE
            };
        }

        btnRequest.setOnClickListener(v -> checkPermissions());

        updateStatus();
    }

    private void checkPermissions() {

        boolean allGranted = true;

        for (String permission : permissions) {
            if (ContextCompat.checkSelfPermission(this, permission)
                    != PackageManager.PERMISSION_GRANTED) {
                allGranted = false;
                break;
            }
        }

        if (allGranted) {
            Toast.makeText(this, "All permissions granted!",
                    Toast.LENGTH_SHORT).show();
        } else {
            ActivityCompat.requestPermissions(
                    this, permissions, PERMISSION_REQUEST_CODE);
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode,
                                           @NonNull String[] permissions,
                                           @NonNull int[] grantResults) {

        super.onRequestPermissionsResult(
                requestCode, permissions, grantResults);

        if (requestCode == PERMISSION_REQUEST_CODE) {

            boolean allGranted = grantResults.length > 0;

            for (int result : grantResults) {
                if (result != PackageManager.PERMISSION_GRANTED) {
                    allGranted = false;
                    break;
                }
            }

            if (allGranted) {
                Toast.makeText(this, "All permissions granted!",
                        Toast.LENGTH_LONG).show();
            } else {
                Toast.makeText(this, "Some permissions denied.",
                        Toast.LENGTH_LONG).show();
            }

            updateStatus();
        }
    }

    private void updateStatus() {

        boolean cameraGranted =
                ContextCompat.checkSelfPermission(this,
                        Manifest.permission.CAMERA)
                        == PackageManager.PERMISSION_GRANTED;

        boolean readGranted;
        boolean writeGranted;

        if (Build.VERSION.SDK_INT >= 33) {

            readGranted =
                    ContextCompat.checkSelfPermission(this,
                            Manifest.permission.READ_MEDIA_IMAGES)
                            == PackageManager.PERMISSION_GRANTED;

            writeGranted = true;

        } else if (Build.VERSION.SDK_INT >= 29) {

            readGranted =
                    ContextCompat.checkSelfPermission(this,
                            Manifest.permission.READ_EXTERNAL_STORAGE)
                            == PackageManager.PERMISSION_GRANTED;

            writeGranted = true;

        } else {

            readGranted =
                    ContextCompat.checkSelfPermission(this,
                            Manifest.permission.READ_EXTERNAL_STORAGE)
                            == PackageManager.PERMISSION_GRANTED;

            writeGranted =
                    ContextCompat.checkSelfPermission(this,
                            Manifest.permission.WRITE_EXTERNAL_STORAGE)
                            == PackageManager.PERMISSION_GRANTED;
        }

        String status =
                "Camera: " +
                        (cameraGranted ? "✅ GRANTED" : "❌ DENIED") + "\n" +

                        "Read Storage: " +
                        (readGranted ? "✅ GRANTED" : "❌ DENIED") + "\n" +

                        "Write Storage: " +
                        (writeGranted ? "✅ GRANTED" : "❌ DENIED");

        SpannableString result = new SpannableString(status);

        int start = 0;

        boolean[] granted = {
                cameraGranted, readGranted, writeGranted
        };

        String[] lines = status.split("\n");

        for (int i = 0; i < lines.length; i++) {

            int color = granted[i] ? Color.rgb(0, 160, 0) : Color.RED;

            result.setSpan(
                    new ForegroundColorSpan(color),
                    start + lines[i].indexOf(granted[i] ? "✅" : "❌"),
                    start + lines[i].indexOf(granted[i] ? "✅" : "❌") + 2,
                    Spanned.SPAN_EXCLUSIVE_EXCLUSIVE
            );

            start += lines[i].length() + 1;
        }

        tvStatus.setText(result);
    }
}

```

## AndroidManifest.xml:

```
<uses-permission android:name="android.permission.CAMERA" />

<uses-permission
    android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />

<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" />

<uses-permission
     android:name="android.permission.READ_MEDIA_IMAGES" />
```

## OUTPUT

<img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/8c813d8b-315e-4d43-b5c9-40207caebbba" />

## RESULT

Thus a Simple Android Application to request storage and camera permission at RunTime in Android Studio is developed and executed successfully.

