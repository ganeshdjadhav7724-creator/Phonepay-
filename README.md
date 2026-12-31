package com.naman.phonepay;

import android.Manifest;
import android.content.pm.PackageManager;
import android.os.Bundle;
import android.text.InputType;
import android.view.Gravity;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.LinearLayout;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;
import androidx.biometric.BiometricPrompt;
import com.google.zxing.integration.android.IntentIntegrator;
import com.google.zxing.integration.android.IntentResult;
import android.content.Intent;
import java.util.concurrent.Executor;

public class MainActivity extends AppCompatActivity {
    private int balance = 999999999;
    private String payeeName = "";
    private String upiId = "";
    private TextView balanceView, detailsView;
    private final int blue = 0xFF168DE2;

    @Override public void onCreate(Bundle saved) {
        super.onCreate(saved);
        showLock();
    }

    private void showLock() {
        LinearLayout root = base();
        title(root, "PhonePay");
        title(root, "🔐 Fingerprint Lock");
        TextView note = text("Unlock this demo wallet with your phone's biometric prompt.");
        root.addView(note);
        Button unlock = button("Unlock with fingerprint");
        root.addView(unlock);
        unlock.setOnClickListener(v -> {
            Executor executor = ContextCompat.getMainExecutor(this);
            BiometricPrompt prompt = new BiometricPrompt(this, executor, new BiometricPrompt.AuthenticationCallback() {
                @Override public void onAuthenticationSucceeded(BiometricPrompt.AuthenticationResult result) { super.onAuthenticationSucceeded(result); showHome(); }
                @Override public void onAuthenticationError(int code, CharSequence msg) { super.onAuthenticationError(code, msg); Toast.makeText(MainActivity.this, msg, Toast.LENGTH_SHORT).show(); }
            });
            BiometricPrompt.PromptInfo info = new BiometricPrompt.PromptInfo.Builder().setTitle("Unlock PhonePay DEMO").setSubtitle("Use fingerprint or device screen lock").setAllowedAuthenticators(BiometricPrompt.Authenticators.BIOMETRIC_WEAK | BiometricPrompt.Authenticators.DEVICE_CREDENTIAL).build();
            prompt.authenticate(info);
        });
        setContentView(root);
    }

    private void showHome() {
        LinearLayout root = base();
        title(root, "PhonePay");
        TextView demo = text("DEMO WALLET • NO REAL MONEY"); demo.setTextColor(0xFFB3261E); root.addView(demo);
        TextView label = text("Demo balance"); root.addView(label);
        balanceView = text("₹" + String.format(java.util.Locale.US, "%,d", balance)); balanceView.setTextSize(30); balanceView.setTextColor(blue); root.addView(balanceView);
        Button scan = button("▦  Scan UPI QR"); root.addView(scan);
        Button send = button("Send demo money"); root.addView(send);
        Button history = button("Transaction history"); root.addView(history);
        detailsView = text("Scan a QR code to view the payee details."); root.addView(detailsView);
        TextView disclaimer = text("This app only simulates payments. It does not connect to UPI or banks."); root.addView(disclaimer);
        scan.setOnClickListener(v -> scanQr());
        send.setOnClickListener(v -> sendDemo());
        history.setOnClickListener(v -> Toast.makeText(this, "Demo history is not saved in this starter version.", Toast.LENGTH_LONG).show());
        setContentView(root);
    }

    private void scanQr() {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.CAMERA}, 41); return;
        }
        IntentIntegrator integrator = new IntentIntegrator(this);
        integrator.setPrompt("Scan a UPI QR code • DEMO ONLY");
        integrator.setBeepEnabled(false);
        integrator.setOrientationLocked(true);
        integrator.initiateScan();
    }

    @Override protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        IntentResult result = IntentIntegrator.parseActivityResult(requestCode, resultCode, data);
        if (result != null && result.getContents() != null) {
            String raw = result.getContents();
            String pa = param(raw, "pa");
            String pn = param(raw, "pn");
            String name = decode(pn);
            String vpa = decode(pa);
            payeeName = name.isEmpty() ? "Name not included in QR" : name;
            upiId = vpa;
            String mobile = "Not provided in QR";
            detailsView.setText("QR details (DEMO)\nName: " + payeeName + "\nMobile: " + mobile + "\nUPI ID: " + (upiId.isEmpty() ? "Not provided" : upiId) + "\n\nOnly details encoded in the QR can be shown. A UPI QR usually does not contain a mobile number.");
            new androidx.appcompat.app.AlertDialog.Builder(this).setTitle("Payee details • DEMO").setMessage("Name: " + payeeName + "\nUPI ID: " + (upiId.isEmpty() ? "Not provided" : upiId) + "\nMobile: Not provided in QR\n\nThis is not a verified identity.").setPositiveButton("Continue to demo", (d,w) -> sendDemo()).setNegativeButton("Cancel", null).show();
        }
    }

    private void sendDemo() {
        if (payeeName.isEmpty()) { Toast.makeText(this, "First scan a UPI QR code.", Toast.LENGTH_SHORT).show(); return; }
        EditText amount = new EditText(this); amount.setHint("Amount in ₹"); amount.setInputType(InputType.TYPE_CLASS_NUMBER);
        new androidx.appcompat.app.AlertDialog.Builder(this).setTitle("Demo payment to " + payeeName).setView(amount).setPositiveButton("Pay demo", (d,w) -> {
            String val = amount.getText().toString().trim();
            try { int n = Integer.parseInt(val); if (n <= 0 || n > balance) throw new NumberFormatException(); balance -= n; showSuccess(n); }
            catch (Exception e) { Toast.makeText(this, "Enter a valid demo amount.", Toast.LENGTH_SHORT).show(); }
        }).setNegativeButton("Cancel", null).show();
    }

    private void showSuccess(int amount) {
        LinearLayout root = base();
        TextView check = text("✓"); check.setTextSize(54); check.setTextColor(0xFF168A45); root.addView(check);
        TextView success = text("Demo Payment Successful"); success.setTextColor(0xFF168A45); success.setTextSize(24); root.addView(success);
        title(root, "₹" + String.format(java.util.Locale.US, "%,d", amount));
        root.addView(text("Paid to: " + payeeName));
        root.addView(text("UPI ID: " + (upiId.isEmpty() ? "Not provided" : upiId)));
        TextView warning = text("DEMO ONLY • No money was transferred"); warning.setTextColor(0xFFB3261E); root.addView(warning);
        Button home = button("Back to home"); root.addView(home); home.setOnClickListener(v -> showHome());
    }

    private String param(String uri, String key) {
        try { String query = uri.substring(uri.indexOf('?') + 1); for (String p : query.split("&")) { String[] kv = p.split("=", 2); if (kv.length == 2 && kv[0].equalsIgnoreCase(key)) return kv[1]; } } catch (Exception ignored) {} return "";
    }
    private String decode(String s) { try { return java.net.URLDecoder.decode(s, "UTF-8"); } catch (Exception e) { return s; } }
    private LinearLayout base() { LinearLayout l = new LinearLayout(this); l.setOrientation(LinearLayout.VERTICAL); l.setPadding(28, 48, 28, 28); l.setGravity(Gravity.TOP|Gravity.CENTER_HORIZONTAL); l.setBackgroundColor(0xFFF5FAFF); return l; }
    private void title(LinearLayout l, String s) { TextView t = text(s); t.setTextSize(27); t.setTextColor(blue); t.setPadding(0, 10, 0, 18); l.addView(t); }
    private TextView text(String s) { TextView t = new TextView(this); t.setText(s); t.setTextSize(17); t.setTextColor(0xFF17212B); t.setPadding(0, 10, 0, 10); return t; }
    private Button button(String s) { Button b = new Button(this); b.setText(s); b.setAllCaps(false); b.setTextColor(0xFFFFFFFF); b.setBackgroundTintList(android.content.res.ColorStateList.valueOf(blue)); LinearLayout.LayoutParams p = new LinearLayout.LayoutParams(-1, -2); p.setMargins(0, 10, 0, 10); b.setLayoutParams(p); return b; }
}
