# Voice Input - Audio Recording & Smart Insertion
## Key Implementation Details

---

## Audio Recording with Silence Detection

### Overview
The audio recorder has TWO ways to stop recording:
1. **Manual**: User clicks the recording icon again
2. **Automatic**: System detects 3 seconds of continuous silence

### Silence Detection Algorithm

```python
import numpy as np
import pyaudio
import wave
import tempfile
from threading import Thread, Event

class SmartAudioRecorder:
    def __init__(self, silence_threshold=500, silence_duration=3.0):
        # Audio settings
        self.RATE = 16000  # 16kHz for Whisper
        self.CHUNK = 1024
        self.FORMAT = pyaudio.paInt16
        
        # Silence detection settings
        self.silence_threshold = silence_threshold  # RMS amplitude threshold
        self.silence_duration = silence_duration  # seconds of silence before auto-stop
        
        # State tracking
        self.is_recording = False
        self.stop_event = Event()
        self.frames = []
        self.consecutive_silent_chunks = 0
        
    def is_silence(self, audio_chunk):
        """
        Determine if an audio chunk is silence
        Returns: True if silent, False if sound detected
        """
        # Convert bytes to numpy array
        audio_data = np.frombuffer(audio_chunk, dtype=np.int16)
        
        # Calculate RMS (Root Mean Square) amplitude
        rms = np.sqrt(np.mean(audio_data**2))
        
        # Return True if below threshold (silence)
        return rms < self.silence_threshold
    
    def start_recording(self, callback_silence_update=None, callback_complete=None):
        """
        Start recording with silence detection
        
        Args:
            callback_silence_update: Function to call with remaining silence time
            callback_complete: Function to call when recording completes
        """
        self.is_recording = True
        self.stop_event.clear()
        self.frames = []
        self.consecutive_silent_chunks = 0
        
        # Start recording in separate thread to not block UI
        thread = Thread(target=self._record_loop, args=(callback_silence_update, callback_complete))
        thread.daemon = True
        thread.start()
        
    def _record_loop(self, callback_silence_update, callback_complete):
        """Internal recording loop"""
        p = pyaudio.PyAudio()
        
        try:
            stream = p.open(
                format=self.FORMAT,
                channels=1,
                rate=self.RATE,
                input=True,
                frames_per_buffer=self.CHUNK
            )
            
            print("🎤 Recording started... (Pause for 3 seconds to auto-stop)")
            
            silence_chunks_needed = int(self.RATE / self.CHUNK * self.silence_duration)
            
            while self.is_recording and not self.stop_event.is_set():
                # Read audio chunk
                data = stream.read(self.CHUNK, exception_on_overflow=False)
                self.frames.append(data)
                
                # Check for silence
                if self.is_silence(data):
                    self.consecutive_silent_chunks += 1
                    
                    # Calculate remaining silence time
                    remaining = self.silence_duration - (
                        self.consecutive_silent_chunks * self.CHUNK / self.RATE
                    )
                    
                    # Notify UI of silence countdown
                    if callback_silence_update and remaining > 0:
                        callback_silence_update(remaining)
                    
                    # Check if we've reached silence threshold
                    if self.consecutive_silent_chunks >= silence_chunks_needed:
                        print("🔇 Silence detected - auto-stopping")
                        self.is_recording = False
                        break
                else:
                    # Sound detected - reset silence counter
                    if self.consecutive_silent_chunks > 0:
                        self.consecutive_silent_chunks = 0
                        # Hide silence indicator
                        if callback_silence_update:
                            callback_silence_update(None)  # None = hide indicator
            
            stream.stop_stream()
            stream.close()
            
            # Save audio file
            audio_file = self._save_audio()
            
            # Notify completion
            if callback_complete:
                callback_complete(audio_file)
                
        except Exception as e:
            print(f"❌ Recording error: {e}")
            if callback_complete:
                callback_complete(None)
        finally:
            p.terminate()
    
    def stop_recording(self):
        """Manually stop recording"""
        print("⏹ Stopping recording...")
        self.is_recording = False
        self.stop_event.set()
    
    def _save_audio(self):
        """Save recorded frames to WAV file"""
        if not self.frames:
            return None
        
        # Create temporary file
        temp_file = tempfile.NamedTemporaryFile(suffix=".wav", delete=False)
        
        wf = wave.open(temp_file.name, 'wb')
        wf.setnchannels(1)
        wf.setsampwidth(pyaudio.PyAudio().get_sample_size(self.FORMAT))
        wf.setframerate(self.RATE)
        wf.writeframes(b''.join(self.frames))
        wf.close()
        
        print(f"💾 Audio saved to: {temp_file.name}")
        return temp_file.name


# Example usage:
if __name__ == "__main__":
    recorder = SmartAudioRecorder()
    
    def on_silence_update(remaining_seconds):
        if remaining_seconds is not None:
            print(f"🔇 Silence: {int(remaining_seconds) + 1}s remaining...")
        else:
            print("🔊 Sound detected!")
    
    def on_complete(audio_file):
        if audio_file:
            print(f"✅ Recording complete: {audio_file}")
        else:
            print("❌ Recording failed")
    
    recorder.start_recording(
        callback_silence_update=on_silence_update,
        callback_complete=on_complete
    )
    
    # Keep main thread alive
    import time
    try:
        while recorder.is_recording:
            time.sleep(0.1)
    except KeyboardInterrupt:
        recorder.stop_recording()
```

---

## Visual Feedback for Silence Detection

### Option 1: Tooltip Update (Simplest)
Update the tray icon tooltip dynamically:
```python
def update_tooltip_with_silence(remaining_seconds):
    if remaining_seconds:
        tooltip = f"Recording... 🔇 Silence: {int(remaining_seconds) + 1}s"
    else:
        tooltip = "Recording... Click to stop"
    indicator.set_tooltip_text(tooltip)
```

### Option 2: Small Overlay Indicator
Show a tiny floating indicator near the tray icon:
```python
class SilenceIndicator:
    def __init__(self):
        self.window = Gtk.Window()
        self.window.set_decorated(False)  # No title bar
        self.window.set_keep_above(True)
        self.window.set_type_hint(Gtk.WindowTypeHint.NOTIFICATION)
        
        # Position near top-right (near tray)
        screen = self.window.get_screen()
        self.window.move(screen.get_width() - 150, 50)
        
        # Label
        self.label = Gtk.Label()
        self.label.set_markup("<span size='large'>🔇 3s</span>")
        self.window.add(self.label)
        
    def show(self, remaining_seconds):
        seconds = int(remaining_seconds) + 1
        self.label.set_markup(f"<span size='large'>🔇 {seconds}s</span>")
        self.window.show_all()
        
    def hide(self):
        self.window.hide()
```

### Option 3: Notification (Non-intrusive)
Show a desktop notification when silence is first detected:
```python
def on_silence_detected():
    notification = Notify.Notification.new(
        "Voice Input",
        "Silence detected - stopping in 3 seconds...",
        "audio-input-microphone"
    )
    notification.set_urgency(Notify.Urgency.LOW)
    notification.show()
```

---

## Smart Text Insertion Logic

### Overview
After transcription, the system tries to insert text intelligently:
1. **First**, attempt to insert at cursor position
2. **If that fails**, copy to clipboard and notify user

### Implementation

```python
import subprocess
from gi.repository import Notify, Gdk

class SmartTextInserter:
    def __init__(self):
        Notify.init("Voice Input")
        
    def insert_text(self, text):
        """
        Smart insertion: Try cursor insertion, fallback to clipboard
        """
        # Try to insert at cursor position
        success = self._try_cursor_insertion(text)
        
        if success:
            self._show_success_notification()
        else:
            self._fallback_to_clipboard(text)
    
    def _try_cursor_insertion(self, text):
        """
        Attempt to insert text at cursor position using xdotool
        Returns: True if successful, False if failed
        """
        try:
            # Method 1: Direct typing with xdotool
            # Works best for ASCII and when input field is active
            result = subprocess.run(
                ['xdotool', 'type', '--', text],
                capture_output=True,
                timeout=5
            )
            
            if result.returncode == 0:
                return True
            
            # Method 2: Clipboard paste (better for Chinese)
            return self._clipboard_paste_method(text)
            
        except Exception as e:
            print(f"Insertion error: {e}")
            return False
    
    def _clipboard_paste_method(self, text):
        """
        Alternative: Copy to clipboard and simulate Ctrl+V
        Better for Chinese characters
        """
        try:
            # Copy to clipboard
            clipboard = Gdk.Display.get_default().get_clipboard()
            clipboard.set_text(text, -1)
            
            # Small delay to ensure clipboard is set
            import time
            time.sleep(0.1)
            
            # Simulate Ctrl+V
            result = subprocess.run(
                ['xdotool', 'key', 'ctrl+v'],
                capture_output=True,
                timeout=2
            )
            
            return result.returncode == 0
            
        except Exception as e:
            print(f"Clipboard paste error: {e}")
            return False
    
    def _fallback_to_clipboard(self, text):
        """
        Fallback: Just copy to clipboard and notify user
        """
        try:
            # Copy to clipboard
            clipboard = Gdk.Display.get_default().get_clipboard()
            clipboard.set_text(text, -1)
            
            # Show notification with instructions
            notification = Notify.Notification.new(
                "Text Copied to Clipboard",
                "No text field was selected.\n\n"
                "📋 Text is ready to paste:\n"
                "• Right-click → Paste\n"
                "• Or press Ctrl+V",
                "edit-copy"
            )
            notification.set_urgency(Notify.Urgency.NORMAL)
            notification.set_timeout(5000)  # 5 seconds
            notification.show()
            
            print("📋 Text copied to clipboard")
            
        except Exception as e:
            print(f"Clipboard fallback error: {e}")
            self._show_error_notification(str(e))
    
    def _show_success_notification(self):
        """Show success notification"""
        notification = Notify.Notification.new(
            "Text Inserted",
            "✓ Your speech has been typed",
            "emblem-default"
        )
        notification.set_urgency(Notify.Urgency.LOW)
        notification.set_timeout(2000)  # 2 seconds
        notification.show()
        
        print("✅ Text inserted successfully")
    
    def _show_error_notification(self, error_msg):
        """Show error notification"""
        notification = Notify.Notification.new(
            "Insertion Failed",
            f"Could not insert text:\n{error_msg}",
            "dialog-error"
        )
        notification.set_urgency(Notify.Urgency.CRITICAL)
        notification.show()


# Example usage:
if __name__ == "__main__":
    inserter = SmartTextInserter()
    
    # Simulate transcription result
    transcribed_text = "Hello, this is a test message in English and 你好世界 in Chinese."
    
    # Try to insert
    inserter.insert_text(transcribed_text)
```

---

## Detecting Active Text Fields

### Challenge
Determining if the cursor is in a text field is not trivial on Linux.

### Solutions

**Option 1: Always try, fallback on failure (Recommended)**
- Attempt xdotool insertion
- If it fails or no response, copy to clipboard
- Simple and reliable

**Option 2: Check active window class**
```python
def is_text_field_likely_active():
    """
    Check if active window is likely to have text input
    Not 100% reliable but works for common cases
    """
    try:
        # Get active window name
        result = subprocess.run(
            ['xdotool', 'getactivewindow', 'getwindowname'],
            capture_output=True,
            text=True
        )
        window_name = result.stdout.strip().lower()
        
        # Check for text-related keywords
        text_keywords = [
            'text', 'editor', 'document', 'mail', 'compose',
            'message', 'chat', 'terminal', 'vim', 'code'
        ]
        
        return any(keyword in window_name for keyword in text_keywords)
        
    except:
        return False
```

**Option 3: Test insertion with dummy text**
```python
def test_text_field_active():
    """
    Test if we can insert text by trying a zero-width space
    If it works, we know we can insert the real text
    """
    try:
        # Try inserting zero-width space
        subprocess.run(
            ['xdotool', 'type', '\u200b'],  # Zero-width space
            capture_output=True,
            timeout=1
        )
        # Immediately delete it
        subprocess.run(['xdotool', 'key', 'BackSpace'])
        return True
    except:
        return False
```

---

## Updated Settings Options

### Silence Detection Settings
```json
{
  "silence_detection": {
    "enabled": true,
    "silence_threshold": 500,
    "silence_duration_seconds": 3.0,
    "show_countdown": true
  }
}
```

### Insertion Settings
```json
{
  "insertion": {
    "preferred_method": "cursor",
    "fallback_to_clipboard": true,
    "show_success_notification": true,
    "notification_duration_ms": 2000
  }
}
```

---

## Settings GUI for These Features

```python
class AudioSettings:
    def create_settings_page(self):
        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=10)
        
        # Silence detection toggle
        silence_check = Gtk.CheckButton(
            label="Auto-stop recording after silence"
        )
        silence_check.set_active(True)
        box.pack_start(silence_check, False, False, 0)
        
        # Silence duration
        duration_box = Gtk.Box(spacing=10)
        duration_label = Gtk.Label(label="Silence duration:", xalign=0)
        duration_box.pack_start(duration_label, False, False, 0)
        
        duration_spin = Gtk.SpinButton()
        duration_spin.set_range(1, 10)
        duration_spin.set_value(3)
        duration_spin.set_increments(0.5, 1)
        duration_box.pack_start(duration_spin, False, False, 0)
        
        seconds_label = Gtk.Label(label="seconds")
        duration_box.pack_start(seconds_label, False, False, 0)
        box.pack_start(duration_box, False, False, 0)
        
        # Silence threshold
        threshold_box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=5)
        threshold_label = Gtk.Label(
            label="Microphone sensitivity (lower = more sensitive):",
            xalign=0
        )
        threshold_box.pack_start(threshold_label, False, False, 0)
        
        threshold_scale = Gtk.Scale.new_with_range(
            Gtk.Orientation.HORIZONTAL, 100, 2000, 50
        )
        threshold_scale.set_value(500)
        threshold_scale.set_draw_value(True)
        threshold_box.pack_start(threshold_scale, False, False, 0)
        box.pack_start(threshold_box, False, False, 0)
        
        # Test microphone button
        test_btn = Gtk.Button(label="Test Microphone Levels")
        test_btn.connect("clicked", self.on_test_microphone)
        box.pack_start(test_btn, False, False, 0)
        
        return box
    
    def on_test_microphone(self, widget):
        """Show live microphone levels to help user adjust threshold"""
        # Open a window showing live audio levels
        pass
```

---

## Complete Workflow

1. User clicks tray icon
2. Icon turns RED and starts pulsing
3. System begins recording audio
4. Real-time audio level monitoring
5. If silence detected:
   - Show countdown "🔇 3s... 2s... 1s..."
   - Auto-stop when countdown reaches 0
6. OR user clicks icon again to manually stop
7. Icon changes to spinning loader
8. Audio sent to Whisper API
9. Transcription received
10. Try to insert at cursor position:
    - **Success**: Show "✓ Text inserted!" notification
    - **Failure**: Copy to clipboard + show "📋 Copied to clipboard" notification
11. Icon briefly shows checkmark or clipboard icon
12. Icon returns to idle state (ready for next recording)

---

## Testing Checklist

- [ ] Silence detection triggers after exactly 3 seconds
- [ ] Silence countdown is visible to user
- [ ] Manual click during countdown cancels auto-stop
- [ ] Sound during countdown resets the counter
- [ ] Text insertion works in browser text fields
- [ ] Text insertion works in text editors (gedit, nano)
- [ ] Text insertion works in terminal
- [ ] Chinese characters insert correctly
- [ ] Clipboard fallback works when no text field active
- [ ] Notification shows correct message based on result
- [ ] Settings allow adjusting silence duration
- [ ] Settings allow adjusting sensitivity threshold

---

This implementation provides a smooth, mouse-only workflow with smart auto-stop and intelligent text insertion!
