# NordDSP-x3-
Nord Lead x3
mkdir -p .github/workflows app/src/main/cpp app/src/main/assets/banks app/src/main/java/com/auroradsp/synth/audio

# 1. GitHub Actions (облачная сборка APK)
cat << 'AUD_EOF' > .github/workflows/build.yml
name: Build AuroraDSP APK

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Install NDK and CMake
        run: sdkmanager --install "ndk;26.1.10909125" "cmake;3.22.1"

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Build Debug APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: AuroraDSP-APK
          path: app/build/outputs/apk/debug/app-debug.apk
AUD_EOF

# 2. .gitignore
cat << 'AUD_EOF' > .gitignore
*.iml
.gradle
/local.properties
/.idea
.DS_Store
/build
/captures
.externalNativeBuild
.cxx
AUD_EOF

# 3. settings.gradle.kts
cat << 'AUD_EOF' > settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "AuroraDSP"
include(":app")
AUD_EOF

# 4. Корневой build.gradle.kts
cat << 'AUD_EOF' > build.gradle.kts
plugins {
    id("com.android.application") version "8.5.0" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
AUD_EOF

# 5. gradle.properties
cat << 'AUD_EOF' > gradle.properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
AUD_EOF

# 6. app/build.gradle.kts
cat << 'AUD_EOF' > app/build.gradle.kts
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.auroradsp.synth"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.auroradsp.synth"
        minSdk = 28
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
        externalNativeBuild {
            cmake {
                cppFlags += "-std=c++17"
                arguments += "-DANDROID_STL=c++_shared"
            }
        }
    }

    buildFeatures {
        compose = true
        prefab = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.14"
    }

    externalNativeBuild {
        cmake {
            path = file("src/main/cpp/CMakeLists.txt")
            version = "3.22.1"
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.0")
    implementation(platform("androidx.compose:compose-bom:2024.06.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("com.google.oboe:oboe:1.9.0")
}
AUD_EOF

# 7. AndroidManifest.xml
cat << 'AUD_EOF' > app/src/main/AndroidManifest.xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-feature android:name="android.hardware.audio.low_latency" android:required="false" />
    <uses-feature android:name="android.software.midi" android:required="false" />

    <application
        android:allowBackup="true"
        android:label="AuroraDSP One"
        android:theme="@android:style/Theme.Material.NoActionBar.Fullscreen">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:screenOrientation="landscape">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
AUD_EOF

# 8. CMakeLists.txt
cat << 'AUD_EOF' > app/src/main/cpp/CMakeLists.txt
cmake_minimum_required(VERSION 3.22.1)
project("auroradsp_engine")

find_package(oboe REQUIRED CONFIG)

add_library(auroradsp_engine SHARED
        native-lib.cpp
        SynthEngine.cpp)

target_link_libraries(auroradsp_engine
        log
        oboe::oboe)
AUD_EOF

# 9. SynthEngine.h
cat << 'AUD_EOF' > app/src/main/cpp/SynthEngine.h
#pragma once
#include <oboe/Oboe.h>
#include <vector>
#include <cmath>
#include <atomic>
#include <algorithm>

struct Voice {
    bool active = false;
    int midiNote = -1;
    float velocity = 0.0f;
    double phase[7] = {0.0};
    double phaseInc = 0.0;
    float envLevel = 0.0f;
    int envStage = 0; // 0: Off, 1: Attack, 2: Decay, 3: Sustain, 4: Release
};

class SynthEngine : public oboe::AudioStreamDataCallback {
public:
    SynthEngine();
    ~SynthEngine();
    bool start();
    void stop();
    void noteOn(int midiNote, float velocity);
    void noteOff(int midiNote);
    void allNotesOff();
    void setParameter(int paramId, float value);

    oboe::DataCallbackResult onAudioReady(
        oboe::AudioStream *audioStream,
        void *audioData,
        int32_t numFrames) override;

private:
    std::shared_ptr<oboe::AudioStream> mStream;
    static constexpr int MAX_VOICES = 12;
    Voice voices[MAX_VOICES];
    float sampleRate = 48000.0f;

    std::atomic<int> waveType{0};      // 0: SuperSaw, 1: Pulse, 2: Octaves
    std::atomic<float> detune{0.35f};
    std::atomic<float> pulse{0.5f};
    std::atomic<float> cutoff{8000.0f};
    std::atomic<float> resonance{0.3f};
    std::atomic<float> envMod{0.4f};
    std::atomic<float> attack{0.02f};
    std::atomic<float> decay{0.3f};
    std::atomic<float> sustain{0.75f};
    std::atomic<float> release{0.5f};
    std::atomic<float> reverbMix{0.4f};

    float filterState1 = 0.0f;
    float filterState2 = 0.0f;
    std::vector<float> delayBuffer;
    size_t delayWritePos = 0;

    float renderVoice(Voice& v);
    float applyLowPass(float input, float cutoffHz);
};
AUD_EOF

# 10. SynthEngine.cpp
cat << 'AUD_EOF' > app/src/main/cpp/SynthEngine.cpp
#include "SynthEngine.h"

SynthEngine::SynthEngine() {
    delayBuffer.resize(65536, 0.0f);
}

SynthEngine::~SynthEngine() { stop(); }

bool SynthEngine::start() {
    oboe::AudioStreamBuilder builder;
    builder.setDirection(oboe::Direction::Output)
           ->setPerformanceMode(oboe::PerformanceMode::LowLatency)
           ->setSharingMode(oboe::SharingMode::Exclusive)
           ->setFormat(oboe::AudioFormat::Float)
           ->setChannelCount(oboe::ChannelCount::Stereo)
           ->setDataCallback(this);

    oboe::Result result = builder.openStream(mStream);
    if (result != oboe::Result::OK) return false;
    sampleRate = (float)mStream->getSampleRate();
    return mStream->requestStart() == oboe::Result::OK;
}

void SynthEngine::stop() {
    if (mStream) {
        mStream->stop();
        mStream->close();
        mStream.reset();
    }
}

void SynthEngine::noteOn(int midiNote, float velocity) {
    Voice* target = nullptr;
    for (auto& v : voices) {
        if (!v.active) { target = &v; break; }
    }
    if (!target) {
        // Voice stealing: забираем самый тихий голос
        target = &voices[0];
        for (auto& v : voices) if (v.envLevel < target->envLevel) target = &v;
    }
    target->active = true;
    target->midiNote = midiNote;
    target->velocity = velocity;
    double freq = 440.0 * std::pow(2.0, (midiNote - 69) / 12.0);
    target->phaseInc = freq / sampleRate;
    for (int i = 0; i < 7; ++i) target->phase[i] = 0.0;
    target->envLevel = 0.0f;
    target->envStage = 1;
}

void SynthEngine::noteOff(int midiNote) {
    for (auto& v : voices) {
        if (v.active && v.midiNote == midiNote && v.envStage != 4) v.envStage = 4;
    }
}

void SynthEngine::allNotesOff() {
    for (auto& v : voices) if (v.active) v.envStage = 4;
}

void SynthEngine::setParameter(int paramId, float value) {
    switch (paramId) {
        case 0: waveType.store((int)value); break;
        case 1: detune.store(value); break;
        case 2: cutoff.store(value); break;
        case 3: resonance.store(value); break;
        case 4: attack.store(std::max(0.005f, value)); break;
        case 5: decay.store(std::max(0.01f, value)); break;
        case 6: sustain.store(value); break;
        case 7: release.store(std::max(0.01f, value)); break;
        case 8: reverbMix.store(value); break;
        case 9: pulse.store(std::clamp(value, 0.1f, 0.9f)); break;
        case 10: envMod.store(std::clamp(value, 0.0f, 1.0f)); break;
    }
}

float SynthEngine::renderVoice(Voice& v) {
    float out = 0.0f;
    int mode = waveType.load();
    float dt = detune.load();

    if (mode == 0) {
        // SuperSaw: 7 расстроенных пил
        const float offs[7] = {-0.11f, -0.06f, -0.02f, 0.0f, 0.02f, 0.06f, 0.11f};
        for (int i = 0; i < 7; ++i) {
            v.phase[i] += v.phaseInc * (1.0 + offs[i] * dt);
            if (v.phase[i] >= 1.0) v.phase[i] -= 1.0;
            float saw = (float)(2.0 * v.phase[i] - 1.0);
            out += (i == 3) ? saw * 1.4f : saw * 0.75f;
        }
        out *= 0.18f;
    } else if (mode == 1) {
        // Pulse: 3 квадратных осциллятора с ШИМ
        const float offs[3] = {-0.07f, 0.0f, 0.07f};
        float pw = pulse.load();
        for (int i = 0; i < 3; ++i) {
            v.phase[i] += v.phaseInc * (1.0 + offs[i] * dt * 0.6);
            if (v.phase[i] >= 1.0) v.phase[i] -= 1.0;
            out += (v.phase[i] < pw) ? 1.0f : -1.0f;
        }
        out *= 0.33f;
    } else {
        // Octaves: две расстроенные пилы + октава вверх
        const float offs[3] = {-0.08f, 0.0f, 0.08f};
        for (int i = 0; i < 3; ++i) {
            double inc = (i == 2) ? v.phaseInc * 2.0 : v.phaseInc * (1.0 + offs[i] * dt * 0.7);
            v.phase[i] += inc;
            if (v.phase[i] >= 1.0) v.phase[i] -= 1.0;
            out += (float)(2.0 * v.phase[i] - 1.0);
        }
        out *= 0.33f;
    }
    return out;
}

float SynthEngine::applyLowPass(float input, float cutoffHz) {
    float cut = std::clamp(cutoffHz / (sampleRate * 0.5f), 0.005f, 0.95f);
    float res = std::clamp(resonance.load(), 0.0f, 0.95f) * 3.0f;
    float fb = res + res / (1.0f - cut);
    fb = std::clamp(fb, 0.0f, 2.0f); // защита от самовозбуждения
    filterState1 += cut * (input - filterState1 + fb * (filterState1 - filterState2));
    filterState2 += cut * (filterState1 - filterState2);
    return filterState2;
}

oboe::DataCallbackResult SynthEngine::onAudioReady(
    oboe::AudioStream*, void *audioData, int32_t numFrames) {
    auto* out = static_cast<float *>(audioData);
    float attRate = 1.0f / (std::max(0.005f, attack.load()) * sampleRate);
    float decRate = 1.0f / (std::max(0.01f, decay.load()) * sampleRate);
    float relRate = 1.0f / (std::max(0.01f, release.load()) * sampleRate);
    float susLvl = sustain.load();
    float revMix = reverbMix.load();
    float baseCut = cutoff.load();
    float envModAmt = envMod.load();
    size_t delaySamples = (size_t)(sampleRate * 0.375f);
    if (delaySamples >= delayBuffer.size()) delaySamples = delayBuffer.size() - 1;

    for (int i = 0; i < numFrames; ++i) {
        float mix = 0.0f;
        float maxEnv = 0.0f;

        for (auto& v : voices) {
            if (!v.active) continue;

            if (v.envStage == 1) {
                v.envLevel += attRate;
                if (v.envLevel >= 1.0f) { v.envLevel = 1.0f; v.envStage = 2; }
            } else if (v.envStage == 2) {
                v.envLevel -= decRate;
                if (v.envLevel <= susLvl) { v.envLevel = susLvl; v.envStage = 3; }
            } else if (v.envStage == 4) {
                v.envLevel -= relRate;
                if (v.envLevel <= 0.0f) { v.envLevel = 0.0f; v.active = false; continue; }
            }
            float osc = renderVoice(v);
            mix += osc * v.envLevel * v.velocity;
            if (v.envLevel > maxEnv) maxEnv = v.envLevel;
        }

        // Фильтр открывается вместе с огибающей — «дышащий» трансовый звук
        float modCut = baseCut * (1.0f + envModAmt * maxEnv);
        float filtered = applyLowPass(mix, modCut);

        size_t readPosL = (delayWritePos + delayBuffer.size() - delaySamples) % delayBuffer.size();
        size_t readPosR = (delayWritePos + delayBuffer.size() - delaySamples / 2) % delayBuffer.size();
        float delayedL = delayBuffer[readPosL];
        float delayedR = delayBuffer[readPosR];
        delayBuffer[delayWritePos] = filtered + delayedL * 0.45f;
        delayWritePos = (delayWritePos + 1) % delayBuffer.size();

        out[i * 2]     = std::tanh(filtered + delayedL * revMix);
        out[i * 2 + 1] = std::tanh(filtered + delayedR * revMix);
    }
    return oboe::DataCallbackResult::Continue;
}
AUD_EOF

# 11. native-lib.cpp
cat << 'AUD_EOF' > app/src/main/cpp/native-lib.cpp
#include <jni.h>
#include "SynthEngine.h"

static SynthEngine* engine = nullptr;

extern "C" {

JNIEXPORT void JNICALL
Java_com_auroradsp_synth_audio_SynthBridge_initEngine(JNIEnv*, jobject) {
    if (!engine) {
        engine = new SynthEngine();
        engine->start();
    }
}

JNIEXPORT void JNICALL
Java_com_auroradsp_synth_audio_SynthBridge_noteOn(JNIEnv*, jobject, jint note, jfloat vel) {
    if (engine) engine->noteOn(note, vel);
}

JNIEXPORT void JNICALL
Java_com_auroradsp_synth_audio_SynthBridge_noteOff(JNIEnv*, jobject, jint note) {
    if (engine) engine->noteOff(note);
}

JNIEXPORT void JNICALL
Java_com_auroradsp_synth_audio_SynthBridge_allNotesOff(JNIEnv*, jobject) {
    if (engine) engine->allNotesOff();
}

JNIEXPORT void JNICALL
Java_com_auroradsp_synth_audio_SynthBridge_setParam(JNIEnv*, jobject, jint id, jfloat val) {
    if (engine) engine->setParameter(id, val);
}

}
AUD_EOF

# 12. Банк пресетов
cat << 'AUD_EOF' > app/src/main/assets/banks/aurora_bank.json
{
  "bankName": "AuroraDSP One - Trance Bank",
  "presets": [
    {"name": "Euphoria Lead", "category": "LEADS", "waveType": 0, "detune": 0.42, "pulse": 0.5, "cutoff": 12500.0, "resonance": 0.25, "envMod": 0.30, "attack": 0.01, "decay": 0.30, "sustain": 0.75, "release": 0.45, "reverb": 0.45},
    {"name": "Astral Sphere", "category": "PADS", "waveType": 0, "detune": 0.65, "pulse": 0.5, "cutoff": 2200.0, "resonance": 0.48, "envMod": 0.20, "attack": 1.40, "decay": 1.00, "sustain": 0.80, "release": 2.20, "reverb": 0.75},
    {"name": "Ibiza Pluck", "category": "PLUCKS", "waveType": 2, "detune": 0.28, "pulse": 0.5, "cutoff": 3800.0, "resonance": 0.35, "envMod": 0.70, "attack": 0.005, "decay": 0.12, "sustain": 0.0, "release": 0.35, "reverb": 0.55},
    {"name": "Rolling Bass", "category": "BASSES", "waveType": 1, "detune": 0.10, "pulse": 0.35, "cutoff": 1400.0, "resonance": 0.30, "envMod": 0.50, "attack": 0.005, "decay": 0.20, "sustain": 0.40, "release": 0.12, "reverb": 0.05},
    {"name": "Nebula Pad", "category": "PADS", "waveType": 0, "detune": 0.55, "pulse": 0.5, "cutoff": 1650.0, "resonance": 0.52, "envMod": 0.15, "attack": 1.80, "decay": 1.20, "sustain": 0.85, "release": 2.80, "reverb": 0.80},
    {"name": "CyberGate Lead", "category": "LEADS", "waveType": 0, "detune": 0.50, "pulse": 0.5, "cutoff": 14000.0, "resonance": 0.40, "envMod": 0.35, "attack": 0.008, "decay": 0.35, "sustain": 0.70, "release": 0.30, "reverb": 0.40},
    {"name": "Acid Square", "category": "BASSES", "waveType": 1, "detune": 0.20, "pulse": 0.22, "cutoff": 900.0, "resonance": 0.80, "envMod": 0.80, "attack": 0.005, "decay": 0.18, "sustain": 0.20, "release": 0.20, "reverb": 0.30}
  ]
}
AUD_EOF

# 13a. SynthBridge.kt
cat << 'AUD_EOF' > app/src/main/java/com/auroradsp/synth/audio/SynthBridge.kt
package com.auroradsp.synth.audio

object SynthBridge {
    init {
        System.loadLibrary("auroradsp_engine")
    }
    external fun initEngine()
    external fun noteOn(note: Int, velocity: Float)
    external fun noteOff(note: Int)
    external fun allNotesOff()
    external fun setParam(id: Int, value: Float)
}
AUD_EOF

# 13b. MainActivity.kt
cat << 'AUD_EOF' > app/src/main/java/com/auroradsp/synth/MainActivity.kt
package com.auroradsp.synth

import android.content.Context
import android.content.pm.ActivityInfo
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.detectDragGestures
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.input.pointer.PointerId
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.auroradsp.synth.audio.SynthBridge
import kotlinx.coroutines.delay
import org.json.JSONObject
import kotlin.math.cos
import kotlin.math.sin

val AuroraBg = Color(0xFF0B0F2A)
val AuroraPanel = Color(0xFF161B3D)
val AuroraTeal = Color(0xFF2EE6A8)
val AuroraViolet = Color(0xFF8A7CFF)
val AuroraText = Color(0xFFC9D2F5)
val KeyWhite = Color(0xFFF2F4F8)
val KeyBlack = Color(0xFF14141C)

data class Preset(
    val name: String,
    val category: String,
    val waveType: Int,
    val detune: Float,
    val pulse: Float,
    val cutoff: Float,
    val resonance: Float,
    val envMod: Float,
    val attack: Float,
    val decay: Float,
    val sustain: Float,
    val release: Float,
    val reverb: Float
)

fun loadPresets(context: Context): List<Preset> {
    val list = mutableListOf<Preset>()
    try {
        val jsonStr = context.assets.open("banks/aurora_bank.json").bufferedReader().use { it.readText() }
        val arr = JSONObject(jsonStr).getJSONArray("presets")
        for (i in 0 until arr.length()) {
            val o = arr.getJSONObject(i)
            list.add(
                Preset(
                    name = o.getString("name"),
                    category = o.getString("category"),
                    waveType = o.optInt("waveType", 0),
                    detune = o.optDouble("detune", 0.35).toFloat(),
                    pulse = o.optDouble("pulse", 0.5).toFloat(),
                    cutoff = o.optDouble("cutoff", 8000.0).toFloat(),
                    resonance = o.optDouble("resonance", 0.3).toFloat(),
                    envMod = o.optDouble("envMod", 0.4).toFloat(),
                    attack = o.optDouble("attack", 0.02).toFloat(),
                    decay = o.optDouble("decay", 0.3).toFloat(),
                    sustain = o.optDouble("sustain", 0.75).toFloat(),
                    release = o.optDouble("release", 0.5).toFloat(),
                    reverb = o.optDouble("reverb", 0.4).toFloat()
                )
            )
        }
    } catch (e: Exception) {
        list.add(Preset("Euphoria Lead", "LEADS", 0, 0.42f, 0.5f, 12500f, 0.25f, 0.3f, 0.01f, 0.3f, 0.75f, 0.45f, 0.45f))
    }
    return list
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE
        SynthBridge.initEngine()
        setContent { AuroraScreen() }
    }

    override fun onPause() {
        super.onPause()
        SynthBridge.allNotesOff()
    }
}

@Composable
fun AuroraScreen() {
    val context = LocalContext.current
    val presets = remember { loadPresets(context) }

    var curIdx by remember { mutableIntStateOf(0) }
    var waveType by remember { mutableIntStateOf(presets[0].waveType) }
    var detune by remember { mutableFloatStateOf(presets[0].detune) }
    var pulse by remember { mutableFloatStateOf(presets[0].pulse) }
    var cutoff by remember { mutableFloatStateOf(presets[0].cutoff) }
    var resonance by remember { mutableFloatStateOf(presets[0].resonance) }
    var envMod by remember { mutableFloatStateOf(presets[0].envMod) }
    var attack by remember { mutableFloatStateOf(presets[0].attack) }
    var decay by remember { mutableFloatStateOf(presets[0].decay) }
    var sustain by remember { mutableFloatStateOf(presets[0].sustain) }
    var release by remember { mutableFloatStateOf(presets[0].release) }
    var reverb by remember { mutableFloatStateOf(presets[0].reverb) }
    var octave by remember { mutableIntStateOf(4) }
    var arpMode by remember { mutableIntStateOf(0) } // 0: OFF, 1: UP, 2: DOWN
    var arpBpm by remember { mutableFloatStateOf(132f) }
    val heldNotes = remember { mutableListOf<Int>() }

    fun loadPreset(idx: Int) {
        curIdx = idx
        val p = presets[idx]
        waveType = p.waveType; SynthBridge.setParam(0, p.waveType.toFloat())
        detune = p.detune; SynthBridge.setParam(1, p.detune)
        cutoff = p.cutoff; SynthBridge.setParam(2, p.cutoff)
        resonance = p.resonance; SynthBridge.setParam(3, p.resonance)
        attack = p.attack; SynthBridge.setParam(4, p.attack)
        decay = p.decay; SynthBridge.setParam(5, p.decay)
        sustain = p.sustain; SynthBridge.setParam(6, p.sustain)
        release = p.release; SynthBridge.setParam(7, p.release)
        reverb = p.reverb; SynthBridge.setParam(8, p.reverb)
        pulse = p.pulse; SynthBridge.setParam(9, p.pulse)
        envMod = p.envMod; SynthBridge.setParam(10, p.envMod)
    }

    LaunchedEffect(Unit) { loadPreset(0) }

    // Арпеджиатор: шестнадцатые доли на заданном BPM
    LaunchedEffect(arpMode, arpBpm) {
        if (arpMode == 0) return@LaunchedEffect
        var step = 0
        val stepMs = (60000f / arpBpm / 4f).toLong().coerceAtLeast(40L)
        while (true) {
            if (heldNotes.isNotEmpty()) {
                val notes = heldNotes.distinct().sorted()
                val note = if (arpMode == 1) notes[step % notes.size]
                           else notes[notes.size - 1 - (step % notes.size)]
                SynthBridge.noteOn(note, 0.9f)
                delay(stepMs * 3 / 4)
                SynthBridge.noteOff(note)
                step++
            }
            delay(stepMs)
        }
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .background(AuroraBg)
            .padding(6.dp),
        verticalArrangement = Arrangement.spacedBy(6.dp)
    ) {
        // Верхняя панель
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(54.dp)
                .background(AuroraPanel, RoundedCornerShape(10.dp))
                .padding(horizontal = 12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text("AuroraDSP", color = AuroraTeal, fontSize = 20.sp, fontWeight = FontWeight.Black, letterSpacing = 1.2.sp)
            Spacer(Modifier.width(14.dp))
            Row(
                modifier = Modifier
                    .background(Color.Black, RoundedCornerShape(6.dp))
                    .border(1.dp, AuroraPanel, RoundedCornerShape(6.dp))
                    .padding(horizontal = 12.dp, vertical = 4.dp),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(" ◀ ", color = AuroraTeal, fontSize = 16.sp,
                    modifier = Modifier.clickable { loadPreset((curIdx - 1 + presets.size) % presets.size) })
                Column(horizontalAlignment = Alignment.CenterHorizontally, modifier = Modifier.padding(horizontal = 10.dp)) {
                    Text(presets[curIdx].category, color = AuroraText.copy(alpha = 0.55f), fontSize = 9.sp, fontFamily = FontFamily.Monospace)
                    Text(presets[curIdx].name, color = AuroraTeal, fontSize = 13.sp, fontWeight = FontWeight.Bold, fontFamily = FontFamily.Monospace)
                }
                Text(" ▶ ", color = AuroraTeal, fontSize = 16.sp,
                    modifier = Modifier.clickable { loadPreset((curIdx + 1) % presets.size) })
            }
            Spacer(Modifier.weight(1f))
            Text("OCT C$octave", color = Color.White, fontSize = 12.sp, fontWeight = FontWeight.Bold)
            Box(Modifier
                .background(AuroraViolet.copy(alpha = 0.25f), RoundedCornerShape(6.dp))
                .clickable { if (octave > 2) octave-- }
                .padding(horizontal = 10.dp, vertical = 4.dp)) { Text("-", color = Color.White, fontWeight = FontWeight.Bold) }
            Spacer(Modifier.width(4.dp))
            Box(Modifier
                .background(AuroraViolet.copy(alpha = 0.25f), RoundedCornerShape(6.dp))
                .clickable { if (octave < 6) octave++ }
                .padding(horizontal = 10.dp, vertical = 4.dp)) { Text("+", color = Color.White, fontWeight = FontWeight.Bold) }
        }

        // Панель управления: прокручивается по горизонтали
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .horizontalScroll(rememberScrollState()),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(10.dp)
        ) {
            // Выбор формы волны
            Column(verticalArrangement = Arrangement.spacedBy(4.dp)) {
                listOf("SUPER SAW", "PULSE", "OCTAVES").forEachIndexed { i, label ->
                    val sel = waveType == i
                    Box(
                        modifier = Modifier
                            .background(if (sel) AuroraTeal else AuroraPanel, RoundedCornerShape(6.dp))
                            .border(1.dp, if (sel) AuroraTeal else AuroraViolet.copy(alpha = 0.4f), RoundedCornerShape(6.dp))
                            .clickable { waveType = i; SynthBridge.setParam(0, i.toFloat()) }
                            .padding(horizontal = 10.dp, vertical = 6.dp)
                    ) {
                        Text(label, color = if (sel) Color(0xFF06251B) else AuroraText,
                            fontSize = 10.sp, fontWeight = FontWeight.Bold, fontFamily = FontFamily.Monospace)
                    }
                }
            }
            // Арпеджиатор
            Column(verticalArrangement = Arrangement.spacedBy(4.dp)) {
                listOf("ARP OFF", "ARP UP", "ARP DOWN").forEachIndexed { i, label ->
                    val sel = arpMode == i
                    Box(
                        modifier = Modifier
                            .background(if (sel) AuroraViolet else AuroraPanel, RoundedCornerShape(6.dp))
                            .border(1.dp, if (sel) AuroraViolet else AuroraTeal.copy(alpha = 0.4f), RoundedCornerShape(6.dp))
                            .clickable {
                                arpMode = i
                                if (i == 0) { SynthBridge.allNotesOff(); heldNotes.clear() }
                            }
                            .padding(horizontal = 10.dp, vertical = 6.dp)
                    ) {
                        Text(label, color = if (sel) Color.White else AuroraText,
                            fontSize = 10.sp, fontWeight = FontWeight.Bold, fontFamily = FontFamily.Monospace)
                    }
                }
            }
            SynthKnob("BPM", arpBpm, 60f..200f) { arpBpm = it }
            SynthKnob("DETUNE", detune, 0f..1f) { detune = it; SynthBridge.setParam(1, it) }
            SynthKnob("PULSE", pulse, 0.1f..0.9f) { pulse = it; SynthBridge.setParam(9, it) }
            SynthKnob("CUTOFF", cutoff, 150f..16000f) { cutoff = it; SynthBridge.setParam(2, it) }
            SynthKnob("RESO", resonance, 0f..0.95f) { resonance = it; SynthBridge.setParam(3, it) }
            SynthKnob("ENV MOD", envMod, 0f..1f) { envMod = it; SynthBridge.setParam(10, it) }
            SynthKnob("ATTACK", attack, 0.005f..2.5f) { attack = it; SynthBridge.setParam(4, it) }
            SynthKnob("DECAY", decay, 0.01f..2.5f) { decay = it; SynthBridge.setParam(5, it) }
            SynthKnob("SUSTAIN", sustain, 0f..1f) { sustain = it; SynthBridge.setParam(6, it) }
            SynthKnob("RELEASE", release, 0.05f..3.5f) { release = it; SynthBridge.setParam(7, it) }
            SynthKnob("SPACE", reverb, 0f..0.9f) { reverb = it; SynthBridge.setParam(8, it) }
        }

        // Клавиатура на оставшееся место
        SynthKeyboard(
            baseMidiNote = octave * 12,
            arpActive = arpMode != 0,
            heldNotes = heldNotes,
            modifier = Modifier.fillMaxWidth().weight(1f)
        )
    }
}

@Composable
fun SynthKnob(label: String, value: Float, range: ClosedFloatingPointRange<Float>, onValueChange: (Float) -> Unit) {
    val normalized = ((value - range.start) / (range.endInclusive - range.start)).coerceIn(0f, 1f)
    val normState by rememberUpdatedState(normalized)
    Column(horizontalAlignment = Alignment.CenterHorizontally, modifier = Modifier.width(64.dp)) {
        Box(
            modifier = Modifier
                .size(56.dp)
                .pointerInput(Unit) {
                    detectDragGestures { change, dragAmount ->
                        change.consume()
                        val delta = -dragAmount.y / 220f
                        val newNorm = (normState + delta).coerceIn(0f, 1f)
                        onValueChange(range.start + newNorm * (range.endInclusive - range.start))
                    }
                },
            contentAlignment = Alignment.Center
        ) {
            Canvas(modifier = Modifier.fillMaxSize()) {
                drawArc(Color(0xFF23284A), 135f, 270f, false, style = Stroke(5.dp.toPx(), cap = StrokeCap.Round))
                drawArc(AuroraTeal, 135f, 270f * normalized, false, style = Stroke(5.dp.toPx(), cap = StrokeCap.Round))
                drawCircle(Color(0xFF1B2142), radius = size.minDimension / 2.6f)
                val ang = Math.toRadians(135.0 + 270.0 * normalized)
                val r = size.minDimension / 3.8f
                drawLine(
                    AuroraViolet,
                    Offset(size.width / 2f, size.height / 2f),
                    Offset(size.width / 2f + r * cos(ang).toFloat(), size.height / 2f + r * sin(ang).toFloat()),
                    strokeWidth = 3.dp.toPx(),
                    cap = StrokeCap.Round
                )
            }
        }
        Spacer(Modifier.height(3.dp))
        Text(label, color = AuroraText, fontSize = 9.sp, fontWeight = FontWeight.Bold)
    }
}

@Composable
fun SynthKeyboard(
    baseMidiNote: Int,
    arpActive: Boolean,
    heldNotes: MutableList<Int>,
    modifier: Modifier = Modifier
) {
    val whiteOffsets = listOf(0, 2, 4, 5, 7, 9, 11, 12, 14, 16, 17, 19, 21, 23)
    val blackOffsets = listOf(1, 3, 6, 8, 10, 13, 15, 18, 20, 22)
    // Индекс белой клавиши слева от каждой чёрной
    val blackLeftWhite = listOf(0, 1, 3, 4, 5, 7, 8, 10, 11, 12)
    val pressed = remember { mutableStateMapOf<Int, Int>() }

    fun noteOnAction(note: Int) {
        if (arpActive) { if (note !in heldNotes) heldNotes.add(note) }
        else SynthBridge.noteOn(note, 0.9f)
        pressed[note] = (pressed[note] ?: 0) + 1
    }
    fun noteOffAction(note: Int) {
        if (arpActive) heldNotes.remove(note)
        else SynthBridge.noteOff(note)
        val c = (pressed[note] ?: 1) - 1
        if (c > 0) pressed[note] = c else pressed.remove(note)
    }

    BoxWithConstraints(
        modifier = modifier
            .background(Color(0xFF05060F), RoundedCornerShape(10.dp))
            .padding(3.dp)
    ) {
        val contentW = maxWidth - 6.dp
        val whiteW = contentW / whiteOffsets.size
        val blackW = whiteW * 0.62f
        val blackFrac = 0.6f

        // Белые клавиши
        Row(modifier = Modifier.fillMaxSize()) {
            whiteOffsets.forEach { off ->
                val note = baseMidiNote + off
                val isDown = (pressed[note] ?: 0) > 0
                Box(
                    modifier = Modifier
                        .weight(1f)
                        .fillMaxHeight()
                        .padding(horizontal = 1.dp)
                        .background(
                            if (isDown) AuroraTeal.copy(alpha = 0.55f) else KeyWhite,
                            RoundedCornerShape(bottomStart = 6.dp, bottomEnd = 6.dp)
                        )
                )
            }
        }

        // Чёрные клавиши: точная привязка к границам белых
        blackOffsets.forEachIndexed { idx, off ->
            val note = baseMidiNote + off
            val isDown = (pressed[note] ?: 0) > 0
            Box(
                modifier = Modifier
                    .offset(x = whiteW * (blackLeftWhite[idx] + 0.72f))
                    .width(blackW)
                    .fillMaxHeight(blackFrac)
                    .background(
                        if (isDown) AuroraTeal else KeyBlack,
                        RoundedCornerShape(bottomStart = 4.dp, bottomEnd = 4.dp)
                    )
                    .border(1.dp, Color(0xFF2A2A3C), RoundedCornerShape(bottomStart = 4.dp, bottomEnd = 4.dp))
            )
        }

        // Слой касаний: мультитач + глиссандо
        Box(
            modifier = Modifier
                .fillMaxSize()
                .pointerInput(arpActive, baseMidiNote) {
                    awaitEachGesture {
                        val active = HashMap<PointerId, Int>()
                        try {
                            while (true) {
                                val event = awaitPointerEvent()
                                var allUp = true
                                for (ch in event.changes) {
                                    allUp = allUp && !ch.pressed
                                    val x = ch.position.x
                                    val y = ch.position.y
                                    if (ch.pressed) {
                                        var note: Int? = null
                                        if (y < size.height * blackFrac) {
                                            for (i in blackOffsets.indices) {
                                                val bx = whiteW.toPx() * (blackLeftWhite[i] + 0.72f)
                                                if (x >= bx && x <= bx + blackW.toPx()) {
                                                    note = baseMidiNote + blackOffsets[i]
                                                    break
                                                }
                                            }
                                        }
                                        if (note == null) {
                                            val wi = (x / whiteW.toPx()).toInt().coerceIn(0, whiteOffsets.size - 1)
                                            note = baseMidiNote + whiteOffsets[wi]
                                        }
                                        val prev = active[ch.id]
                                        if (prev != note) {
                                            prev?.let { noteOffAction(it) }
                                            noteOnAction(note)
                                            active[ch.id] = note
                                        }
                                    } else {
                                        active.remove(ch.id)?.let { noteOffAction(it) }
                                    }
                                }
                                if (allUp) break
                            }
                        } finally {
                            active.values.forEach { noteOffAction(it) }
                        }
                    }
                }
        )
    }
}
AUD_EOF

git add .
git commit -m "AuroraDSP One: trance synth with full ADSR, arpeggiator and multitouch keyboard"
git push origin main
echo "✅ Готово! Откройте вкладку Actions в репозитории."
