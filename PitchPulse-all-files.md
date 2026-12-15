# PitchPulse - সব ফাইল (কপি-পেস্ট)

এই ফাইলটা ব্যবহার করে যেকোনো ফাইল আলাদা করে বানানো যাবে। প্রতিটি সেকশনের শিরোনামই ফাইলের পাথ।

## `.github/workflows/build_apk.yml`

```yaml
name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Set up Gradle 8.7
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Build debug APK
        run: gradle assembleDebug --no-daemon --stacktrace

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk

```

## `.gitignore`

```
*.iml
.gradle/
build/
local.properties
.idea/

```

## `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp")
}

android {
    namespace = "com.pitchpulse.app"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.pitchpulse.app"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release { isMinifyEnabled = false }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true }
    composeOptions { kotlinCompilerExtensionVersion = "1.5.14" }
    packaging { resources { excludes += "/META-INF/{AL2.0,LGPL2.1}" } }
}

dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.10.01"))
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.3")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-core")
    implementation("androidx.navigation:navigation-compose:2.8.4")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")

    // Networking
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-gson:2.11.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("com.google.code.gson:gson:2.10.1")

    // Team crests (football-data.org crests are SVG, so coil-svg is required)
    implementation("io.coil-kt:coil-compose:2.6.0")
    implementation("io.coil-kt:coil-svg:2.6.0")

    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")
}

```

## `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".PitchApp"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:label="@string/app_name"
        android:theme="@style/Theme.PitchPulse">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>

```

## `app/src/main/java/com/pitchpulse/app/MainActivity.kt`

```kotlin
package com.pitchpulse.app

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.List
import androidx.compose.material.icons.filled.Home
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.compose.LifecycleEventEffect
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
import com.pitchpulse.app.ui.*
import com.pitchpulse.app.ui.theme.LocalPalette
import com.pitchpulse.app.ui.theme.PitchTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val vm: MainViewModel = viewModel()
            val settings by vm.settings.collectAsState()
            PitchTheme(settings.dark) { AppRoot(vm) }
        }
    }
}

@Composable
fun AppRoot(vm: MainViewModel) {
    val p = LocalPalette.current
    val nav = rememberNavController()
    val settings by vm.settings.collectAsState()
    val items by vm.slipItems.collectAsState()
    val route = nav.currentBackStackEntryAsState().value?.destination?.route
    var showWallet by remember { mutableStateOf(false) }
    var showSlip by remember { mutableStateOf(false) }
    val balanceText = money(settings.balance, settings.currency)

    // open / resume -> fetch now and start the silent 60 s ticker; leaving the app stops polling (saves quota)
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) { vm.onResume() }
    LifecycleEventEffect(Lifecycle.Event.ON_PAUSE) { vm.onPause() }

    fun go(r: String) {
        nav.navigate(r) {
            popUpTo("home") { saveState = true }
            launchSingleTop = true
            restoreState = true
        }
    }

    Scaffold(
        containerColor = p.bg, contentColor = p.ink,
        bottomBar = {
            if (route == "home" || route == "history") {
                NavigationBar(containerColor = p.card) {
                    val colors = NavigationBarItemDefaults.colors(
                        selectedIconColor = p.primary, selectedTextColor = p.primary,
                        unselectedIconColor = p.sub, unselectedTextColor = p.sub,
                        indicatorColor = p.chip
                    )
                    NavigationBarItem(
                        selected = route == "home", onClick = { go("home") }, colors = colors,
                        icon = { Icon(Icons.Filled.Home, null) }, label = { Text("Sports") }
                    )
                    NavigationBarItem(
                        selected = route == "history", onClick = { go("history") }, colors = colors,
                        icon = { Icon(Icons.AutoMirrored.Filled.List, null) }, label = { Text("My bets") }
                    )
                }
            }
        }
    ) { pad ->
        Box(Modifier.padding(pad).fillMaxSize()) {
            NavHost(nav, startDestination = "home") {
                composable("home") {
                    SportsbookScreen(
                        vm, balanceText, settings.dark,
                        onWallet = { showWallet = true }, onTheme = { vm.toggleTheme() },
                        onOpenMatch = { nav.navigate("match/$it") }
                    )
                }
                composable("history") {
                    BetHistoryScreen(
                        vm, balanceText, settings.dark,
                        onWallet = { showWallet = true }, onTheme = { vm.toggleTheme() },
                        onOpen = { nav.navigate("bet/$it") }
                    )
                }
                composable("match/{id}", arguments = listOf(navArgument("id") { type = NavType.IntType })) { e ->
                    MatchDetailsScreen(vm, e.arguments!!.getInt("id")) { nav.popBackStack() }
                }
                composable("bet/{id}", arguments = listOf(navArgument("id") { type = NavType.LongType })) { e ->
                    BetDetailsScreen(vm, e.arguments!!.getLong("id")) { nav.popBackStack() }
                }
            }
            if (items.isNotEmpty() && route != null && !route.startsWith("bet")) {
                val total = items.fold(1.0) { a, i -> a * i.odds }
                Row(
                    Modifier.align(Alignment.BottomCenter).padding(12.dp).fillMaxWidth()
                        .clip(RoundedCornerShape(14.dp)).background(p.win)
                        .clickable { showSlip = true }.padding(horizontal = 16.dp, vertical = 14.dp),
                    horizontalArrangement = Arrangement.SpaceBetween
                ) {
                    Text("Bet slip (${items.size})", color = Color.White, fontWeight = FontWeight.Bold)
                    Text("Odds ${fmtOdds(total)}", color = Color.White, fontWeight = FontWeight.Bold)
                }
            }
        }
    }

    if (showWallet) {
        WalletDialog(
            balance = settings.balance, currency = settings.currency,
            onSave = { b, c -> vm.setWallet(b, c); showWallet = false },
            onDismiss = { showWallet = false }
        )
    }
    if (showSlip) {
        BetSlipSheet(
            vm,
            onDismiss = { showSlip = false },
            onPlaced = { showSlip = false; go("history") }
        )
    }
}

```

## `app/src/main/java/com/pitchpulse/app/PitchApp.kt`

```kotlin
package com.pitchpulse.app

import android.app.Application
import coil.ImageLoader
import coil.ImageLoaderFactory
import coil.decode.SvgDecoder

/** Coil with SVG support + disk/memory cache for team crests. */
class PitchApp : Application(), ImageLoaderFactory {
    override fun newImageLoader(): ImageLoader =
        ImageLoader.Builder(this)
            .components { add(SvgDecoder.Factory()) }
            .crossfade(true)
            .build()
}

```

## `app/src/main/java/com/pitchpulse/app/data/ApiKeyManager.kt`

```kotlin
package com.pitchpulse.app.data

import com.google.gson.Gson
import kotlinx.coroutines.CancellationException
import retrofit2.Response
import java.text.SimpleDateFormat
import java.util.Calendar
import java.util.Locale
import java.util.TimeZone

enum class Provider { ODDS, FOOTBALL_DATA, API_SPORTS }

/** Persisted in Room (kv table) so exhausted keys stay skipped after a restart. */
class KeyState {
    val active: MutableMap<String, Int> = mutableMapOf()      // provider -> key index in use
    val blocked: MutableMap<String, Long> = mutableMapOf()    // "PROVIDER:index" -> blocked until (ms)
    val remaining: MutableMap<String, Int> = mutableMapOf()   // odds credits left per key
    var spentDay: String = ""
    var spentToday: Int = 0
}

class ApiKeyManager(private val dao: BetDao) {

    // ---- All keys live here only (no key input anywhere in the UI) ----
    // Add a 3rd Odds API key to this list when you have it.
    private val oddsKeys = listOf(
        "85696723949ea3d87470007d1733bcc4",
        "9b882d113be047c8095b0d2a76355e95"
    )
    private val footballDataKeys = listOf(
        "eb455bc0fc2947a2ac5b9d38d9144d2c",
        "a67f00a752ed4ba5bba60bc5be360c15",
        "43af6746f3004023893bf735c0e68d4f"
    )
    private val apiSportsKeys = listOf(
        "76e1f87603ebdc7522a9dfa275ac26ef"
    )

    private val gson = Gson()
    private var state = KeyState()
    private var loaded = false

    private fun keysOf(p: Provider) = when (p) {
        Provider.ODDS -> oddsKeys
        Provider.FOOTBALL_DATA -> footballDataKeys
        Provider.API_SPORTS -> apiSportsKeys
    }

    suspend fun load() {
        if (loaded) return
        loaded = true
        val json = dao.kvGet("key_state") ?: return
        runCatching { gson.fromJson(json, KeyState::class.java) }.getOrNull()?.let { state = it }
    }

    private suspend fun save() {
        val json = synchronized(this) { gson.toJson(state) }
        dao.kvPut(KvEntity("key_state", json))
    }

    /**
     * Calls the API with the active key. On 401/403/429 (or quota text in a 200 body) the key is
     * blocked for a while and the next key is tried at once, silently. Returns null when nothing worked,
     * so the caller can fall back to the backup provider.
     */
    suspend fun <T : Any> execute(
        provider: Provider,
        quotaHit: (T) -> Long? = { null },
        call: suspend (String) -> Response<T>
    ): T? {
        load()
        val list = keysOf(provider)
        if (list.isEmpty()) return null
        val start = synchronized(this) { state.active[provider.name] ?: 0 }
        for (step in list.indices) {
            val i = (start + step) % list.size
            val kid = "${provider.name}:$i"
            val until = synchronized(this) { state.blocked[kid] ?: 0L }
            if (until > System.currentTimeMillis()) continue
            val resp = try {
                call(list[i])
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                return null
            }
            val code = resp.code()
            if (resp.isSuccessful) {
                val body = resp.body() ?: return null
                val blockUntil = quotaHit(body)
                if (blockUntil != null) {
                    block(kid, blockUntil)
                    continue
                }
                onSuccess(provider, i, resp)
                return body
            }
            if (code == 401 || code == 403 || code == 429) {
                block(kid, blockUntil(provider, code))
                continue
            }
            return null   // 404 / 5xx etc: not a key problem
        }
        return null
    }

    private suspend fun block(kid: String, until: Long) {
        synchronized(this) { state.blocked[kid] = until }
        save()
    }

    private suspend fun <T> onSuccess(p: Provider, i: Int, resp: Response<T>) {
        synchronized(this) {
            state.active[p.name] = i
            if (p == Provider.ODDS) {
                val rem = resp.headers()["x-requests-remaining"]?.toDoubleOrNull()?.toInt()
                val last = resp.headers()["x-requests-last"]?.toDoubleOrNull()?.toInt() ?: 0
                rollDay()
                state.spentToday += last
                if (rem != null) {
                    state.remaining["ODDS:$i"] = rem
                    if (rem < 2) state.blocked["ODDS:$i"] = nextMonthStart()
                }
            }
        }
        save()
    }

    private fun blockUntil(p: Provider, code: Int): Long {
        val now = System.currentTimeMillis()
        return when (p) {
            Provider.ODDS -> when (code) {
                401 -> nextMonthStart()          // credits used up (or key invalid)
                429 -> now + 2 * 60_000L
                else -> now + 24 * 3_600_000L
            }
            Provider.FOOTBALL_DATA -> when (code) {
                429 -> now + 90_000L             // 10 requests / minute on the free plan
                403 -> now + 6 * 3_600_000L
                else -> now + 24 * 3_600_000L
            }
            Provider.API_SPORTS -> if (code == 429) nextDayStart() else now + 24 * 3_600_000L
        }
    }

    /**
     * Daily allowance for Odds API credits: what is left across all usable keys, spread over the days
     * left in the month. The first call of a day is always allowed.
     */
    suspend fun oddsBudgetOk(cost: Int): Boolean {
        load()
        return synchronized(this) {
            rollDay()
            if (state.spentToday == 0) return@synchronized true
            val now = System.currentTimeMillis()
            val total = oddsKeys.indices
                .filter { (state.blocked["ODDS:$it"] ?: 0L) <= now }
                .sumOf { state.remaining["ODDS:$it"] ?: 500 }
            val allowance = total / daysLeftInMonth().coerceAtLeast(1)
            state.spentToday + cost <= allowance
        }
    }

    private fun rollDay() {
        val d = utcDay()
        if (state.spentDay != d) {
            state.spentDay = d
            state.spentToday = 0
        }
    }

    private fun utcDay(): String =
        SimpleDateFormat("yyyy-MM-dd", Locale.US).apply { timeZone = TimeZone.getTimeZone("UTC") }
            .format(System.currentTimeMillis())

    private fun utcCal(): Calendar = Calendar.getInstance(TimeZone.getTimeZone("UTC")).apply {
        set(Calendar.HOUR_OF_DAY, 0); set(Calendar.MINUTE, 0); set(Calendar.SECOND, 0); set(Calendar.MILLISECOND, 0)
    }

    private fun nextMonthStart(): Long = utcCal().apply { set(Calendar.DAY_OF_MONTH, 1); add(Calendar.MONTH, 1) }.timeInMillis
    private fun nextDayStart(): Long = utcCal().apply { add(Calendar.DAY_OF_MONTH, 1) }.timeInMillis
    private fun daysLeftInMonth(): Int {
        val c = Calendar.getInstance(TimeZone.getTimeZone("UTC"))
        return c.getActualMaximum(Calendar.DAY_OF_MONTH) - c.get(Calendar.DAY_OF_MONTH) + 1
    }
}

```

## `app/src/main/java/com/pitchpulse/app/data/AppDatabase.kt`

```kotlin
package com.pitchpulse.app.data

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase
import androidx.room.migration.Migration
import androidx.sqlite.db.SupportSQLiteDatabase

@Database(
    entities = [BetEntity::class, BetLegEntity::class, SettingsEntity::class, KvEntity::class],
    version = 2,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun betDao(): BetDao

    companion object {
        @Volatile private var instance: AppDatabase? = null

        // Keeps every saved bet; only adds the cache table.
        private val MIGRATION_1_2 = object : Migration(1, 2) {
            override fun migrate(db: SupportSQLiteDatabase) {
                db.execSQL("CREATE TABLE IF NOT EXISTS `kv` (`id` TEXT NOT NULL, `payload` TEXT NOT NULL, PRIMARY KEY(`id`))")
            }
        }

        fun get(context: Context): AppDatabase =
            instance ?: synchronized(this) {
                instance ?: Room.databaseBuilder(
                    context.applicationContext, AppDatabase::class.java, "pitchpulse.db"
                ).addMigrations(MIGRATION_1_2).build().also { instance = it }
            }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/data/BetDao.kt`

```kotlin
package com.pitchpulse.app.data

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query
import androidx.room.Transaction
import androidx.room.Update
import kotlinx.coroutines.flow.Flow

@Dao
abstract class BetDao {
    @Insert abstract suspend fun insertBet(bet: BetEntity): Long
    @Insert abstract suspend fun insertLegs(legs: List<BetLegEntity>)
    @Update abstract suspend fun updateBet(bet: BetEntity)
    @Update abstract suspend fun updateLeg(leg: BetLegEntity)

    @Query("SELECT * FROM bets ORDER BY placedAt DESC")
    abstract fun betsFlow(): Flow<List<BetEntity>>

    @Query("SELECT * FROM bet_legs ORDER BY id ASC")
    abstract fun legsFlow(): Flow<List<BetLegEntity>>

    @Query("SELECT * FROM bets WHERE status IN ('Accepted','Live')")
    abstract suspend fun activeBets(): List<BetEntity>

    @Query("SELECT * FROM bet_legs WHERE betId = :betId ORDER BY id ASC")
    abstract suspend fun legsOf(betId: Long): List<BetLegEntity>

    @Query("SELECT * FROM settings WHERE id = 1")
    abstract fun settingsFlow(): Flow<SettingsEntity?>

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    abstract suspend fun ensureSettings(s: SettingsEntity)

    @Query("UPDATE settings SET balance = :balance, currency = :currency WHERE id = 1")
    abstract suspend fun setWallet(balance: Double, currency: String)

    @Query("UPDATE settings SET dark = :dark WHERE id = 1")
    abstract suspend fun setDark(dark: Boolean)

    @Query("UPDATE settings SET balance = balance + :delta WHERE id = 1")
    abstract suspend fun addBalance(delta: Double)

    @Query("SELECT payload FROM kv WHERE id = :id")
    abstract suspend fun kvGet(id: String): String?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    abstract suspend fun kvPut(e: KvEntity)

    @Transaction
    open suspend fun placeBet(bet: BetEntity, legs: List<BetLegEntity>) {
        val id = insertBet(bet)
        insertLegs(legs.map { it.copy(betId = id) })
        addBalance(-bet.stake)
    }
}

```

## `app/src/main/java/com/pitchpulse/app/data/Entities.kt`

```kotlin
package com.pitchpulse.app.data

import androidx.room.Entity
import androidx.room.Index
import androidx.room.PrimaryKey

@Entity(tableName = "bets")
data class BetEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val ticket: String,
    val placedAt: Long,
    val type: String,          // Single | Accumulator
    val stake: Double,
    val totalOdds: Double,
    val status: String,        // Accepted | Live | Paid out | Lost
    val payout: Double,
    val currency: String
)

@Entity(tableName = "bet_legs", indices = [Index("betId")])
data class BetLegEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val betId: Long,
    val matchId: Int,
    val leagueName: String,
    val home: String,
    val away: String,
    val kickoff: Long,
    val market: String,
    val selection: String,
    val label: String,
    val odds: Double,
    val homeScore: Int = 0,
    val awayScore: Int = 0,
    val htHome: Int = 0,
    val htAway: Int = 0,
    val minute: Int = 0,
    val isLive: Boolean = false,
    val result: String = "Pending"   // Pending | Won | Lost
)

@Entity(tableName = "settings")
data class SettingsEntity(
    @PrimaryKey val id: Int = 1,
    val balance: Double = 10000.0,
    val currency: String = "K",
    val dark: Boolean = false
)

/** Small key/value store: match cache, API key rotation state. */
@Entity(tableName = "kv")
data class KvEntity(
    @PrimaryKey val id: String,
    val payload: String
)

```

## `app/src/main/java/com/pitchpulse/app/data/FootballApiService.kt`

```kotlin
package com.pitchpulse.app.data

import com.google.gson.JsonElement
import com.google.gson.annotations.SerializedName
import okhttp3.OkHttpClient
import retrofit2.Response
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import retrofit2.http.GET
import retrofit2.http.Header
import retrofit2.http.Path
import retrofit2.http.Query
import java.util.concurrent.TimeUnit

// ---------------- Football-Data.org ----------------
data class FdResponse(val matches: List<FdMatch>? = null)
data class FdMatch(
    val id: Int? = null,
    val utcDate: String? = null,
    val status: String? = null,
    val area: FdArea? = null,
    val competition: FdComp? = null,
    val homeTeam: FdTeam? = null,
    val awayTeam: FdTeam? = null,
    val score: FdScore? = null,
    val match: FdMatch? = null          // some single-match responses wrap the match
)
data class FdArea(val name: String? = null)
data class FdComp(val code: String? = null, val name: String? = null)
data class FdTeam(val name: String? = null, val shortName: String? = null, val crest: String? = null)
data class FdScore(
    val fullTime: FdPair? = null,
    val halfTime: FdPair? = null,
    val regularTime: FdPair? = null,
    val duration: String? = null
)
data class FdPair(val home: Int? = null, val away: Int? = null)

// ---------------- The Odds API ----------------
data class OddsSport(val key: String? = null, val active: Boolean? = null)
data class OddsEvent(
    val id: String? = null,
    @SerializedName("sport_key") val sportKey: String? = null,
    @SerializedName("commence_time") val commenceTime: String? = null,
    @SerializedName("home_team") val homeTeam: String? = null,
    @SerializedName("away_team") val awayTeam: String? = null,
    val bookmakers: List<OddsBook>? = null
)
data class OddsBook(val key: String? = null, val markets: List<OddsMarket>? = null)
data class OddsMarket(val key: String? = null, val outcomes: List<OddsOutcome>? = null)
data class OddsOutcome(val name: String? = null, val price: Double? = null, val point: Double? = null)

// ---------------- API-Football (API-Sports) ----------------
data class AsResponse(val errors: JsonElement? = null, val response: List<AsFixture>? = null)
data class AsFixture(
    val fixture: AsFix? = null,
    val league: AsLeague? = null,
    val teams: AsTeams? = null,
    val goals: AsPair? = null,
    val score: AsScore? = null
)
data class AsFix(val id: Int? = null, val timestamp: Long? = null, val status: AsStatus? = null)
data class AsStatus(@SerializedName("short") val code: String? = null, val elapsed: Int? = null)
data class AsLeague(val name: String? = null, val country: String? = null)
data class AsTeams(val home: AsTeam? = null, val away: AsTeam? = null)
data class AsTeam(val name: String? = null, val logo: String? = null)
data class AsPair(val home: Int? = null, val away: Int? = null)
data class AsScore(val halftime: AsPair? = null, val fulltime: AsPair? = null)

/** API-Sports answers HTTP 200 with an "errors" object when the quota is hit. */
fun asQuotaHit(r: AsResponse): Long? {
    val text = r.errors?.toString() ?: return null
    if (text == "[]" || text == "{}" || text == "null") return null
    val now = System.currentTimeMillis()
    return when {
        text.contains("rateLimit", true) -> now + 70_000L
        text.contains("request", true) || text.contains("limit", true) -> (now / 86_400_000L + 1) * 86_400_000L
        text.contains("token", true) || text.contains("key", true) || text.contains("access", true) -> now + 24 * 3_600_000L
        else -> null
    }
}

interface OddsApi {
    @GET("v4/sports/")
    suspend fun sports(@Query("apiKey") key: String): Response<List<OddsSport>>

    @GET("v4/sports/{sport}/odds/")
    suspend fun odds(
        @Path("sport") sport: String,
        @Query("regions") regions: String,
        @Query("markets") markets: String,
        @Query("apiKey") key: String
    ): Response<List<OddsEvent>>
}

interface FootballDataApi {
    @GET("v4/matches")
    suspend fun matches(
        @Header("X-Auth-Token") token: String,
        @Query("dateFrom") from: String,
        @Query("dateTo") to: String
    ): Response<FdResponse>

    @GET("v4/matches/{id}")
    suspend fun match(@Path("id") id: Int, @Header("X-Auth-Token") token: String): Response<FdMatch>
}

interface ApiSportsApi {
    @GET("fixtures")
    suspend fun live(@Header("x-apisports-key") key: String, @Query("live") live: String): Response<AsResponse>

    @GET("fixtures")
    suspend fun byDate(@Header("x-apisports-key") key: String, @Query("date") date: String): Response<AsResponse>

    @GET("fixtures")
    suspend fun byId(@Header("x-apisports-key") key: String, @Query("id") id: Int): Response<AsResponse>
}

class FootballApiService {
    private val client = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(20, TimeUnit.SECONDS)
        .build()

    private fun <T> build(base: String, c: Class<T>): T =
        Retrofit.Builder().baseUrl(base).client(client)
            .addConverterFactory(GsonConverterFactory.create())
            .build().create(c)

    val odds: OddsApi = build("https://api.the-odds-api.com/", OddsApi::class.java)
    val fd: FootballDataApi = build("https://api.football-data.org/", FootballDataApi::class.java)
    val sports: ApiSportsApi = build("https://v3.football.api-sports.io/", ApiSportsApi::class.java)
}

```

## `app/src/main/java/com/pitchpulse/app/data/FootballRepository.kt`

```kotlin
package com.pitchpulse.app.data

import com.google.gson.Gson
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import java.text.Normalizer
import java.time.Instant
import java.time.LocalDate
import java.time.ZoneOffset

const val API_SPORTS_OFFSET = 100_000_000          // ids from the backup provider
const val ODDS_INTERVAL_MS = 3 * 60_000L           // minimum gap between odds refreshes
private const val SCHEDULE_TTL_MS = 30 * 60_000L   // full 30-day refresh
private const val LIVE_GAP_MS = 20_000L

private val MAIN_LEAGUES = setOf("EPL", "La Liga", "Serie A", "Bundesliga", "UCL")

// our league key -> The Odds API sport key (a plain "soccer" key does not exist there)
private val ODDS_SPORT = mapOf(
    "EPL" to "soccer_epl", "La Liga" to "soccer_spain_la_liga", "Serie A" to "soccer_italy_serie_a",
    "Bundesliga" to "soccer_germany_bundesliga", "UCL" to "soccer_uefa_champs_league",
    "World Cup" to "soccer_fifa_world_cup", "Euro" to "soccer_uefa_european_championship",
    "AFCON" to "soccer_africa_cup_of_nations", "Ligue 1" to "soccer_france_ligue_one",
    "Eredivisie" to "soccer_netherlands_eredivisie", "Primeira Liga" to "soccer_portugal_primeira_liga",
    "Championship" to "soccer_efl_champ"
)

private class Cache(
    val matches: List<Match>? = null,
    val scheduleAt: Long = 0L,
    val oddsAt: Long = 0L,
    val sports: List<String>? = null,
    val sportsAt: Long = 0L
)

class FootballRepository(private val dao: BetDao) {
    private val keys = ApiKeyManager(dao)
    private val api = FootballApiService()
    private val gson = Gson()
    private val lock = Mutex()

    private val _matches = MutableStateFlow<List<Match>>(emptyList())
    val matches: StateFlow<List<Match>> = _matches.asStateFlow()

    private var cacheLoaded = false
    private var scheduleAt = 0L
    private var liveAt = 0L
    private var oddsAt = 0L
    private var oddsSports: Set<String> = emptySet()
    private var oddsSportsAt = 0L
    private val resolveTried = HashMap<Int, Long>()

    fun find(id: Int): Match? = _matches.value.find { it.id == id }
    val lastLiveAt: Long get() = liveAt

    // ------------------------------------------------------------------ cache
    /** Shows the last saved matches immediately (before any network call). */
    suspend fun loadCache() {
        if (cacheLoaded) return
        cacheLoaded = true
        val json = dao.kvGet("match_cache") ?: return
        val c = runCatching { gson.fromJson(json, Cache::class.java) }.getOrNull() ?: return
        scheduleAt = c.scheduleAt
        oddsAt = c.oddsAt
        oddsSportsAt = c.sportsAt
        oddsSports = c.sports.orEmpty().toSet()
        if (_matches.value.isEmpty()) _matches.value = c.matches.orEmpty()
    }

    private suspend fun persist() {
        val c = Cache(_matches.value, scheduleAt, oddsAt, oddsSports.toList(), oddsSportsAt)
        dao.kvPut(KvEntity("match_cache", gson.toJson(c)))
    }

    // ------------------------------------------------------------------ sync
    /** One silent sync step: live scores always, 30-day schedule and odds only when due. */
    suspend fun sync(force: Boolean = false) = lock.withLock {
        loadCache()
        val now = System.currentTimeMillis()
        val scheduleDue = _matches.value.isEmpty() || now - scheduleAt > SCHEDULE_TTL_MS ||
            (force && now - scheduleAt > 120_000L)
        if (scheduleDue) fetchSchedule(now) else if (force || now - liveAt >= LIVE_GAP_MS) fetchLive(now)
        if (oddsDue(force, now)) fetchOdds(now)
        persist()
    }

    private fun oddsTargets(now: Long): List<String> =
        _matches.value
            .filter { it.status == MatchStatus.LIVE || (it.status == MatchStatus.UPCOMING && it.kickoff - now < 6 * 3_600_000L) }
            .mapNotNull { ODDS_SPORT[it.leagueKey] }
            .distinct()
            .filter { oddsSports.isEmpty() || it in oddsSports }

    private fun oddsDue(force: Boolean, now: Long): Boolean {
        val gap = if (force) 60_000L else ODDS_INTERVAL_MS
        return now - oddsAt >= gap && oddsTargets(now).isNotEmpty()
    }

    // ------------------------------------------------------------------ Football-Data.org
    private suspend fun fetchSchedule(now: Long) {
        val today = LocalDate.now(ZoneOffset.UTC)
        val windows = listOf(-15L to -8L, -7L to 0L, 1L to 8L, 9L to 15L)   // API allows short date ranges
        val incoming = ArrayList<Match>()
        val failed = ArrayList<LongRange>()
        var ok = false
        for ((a, b) in windows) {
            val res = keys.execute(Provider.FOOTBALL_DATA) { k ->
                api.fd.matches(k, today.plusDays(a).toString(), today.plusDays(b).toString())
            }
            if (res != null) {
                ok = true
                incoming += res.matches.orEmpty().mapNotNull { fdToMatch(it, now) }
            } else {
                failed += dayMillis(today.plusDays(a)) until dayMillis(today.plusDays(b + 1))
            }
        }
        val prev = _matches.value
        if (ok) {
            val prevOdds = prev.associate { it.id to it.odds }
            val fresh = incoming.map { if (it.odds.isEmpty()) it.copy(odds = prevOdds[it.id].orEmpty()) else it }
            val keepOld = prev.filter { o -> o.id < API_SPORTS_OFFSET && failed.any { o.kickoff in it } }
            val windowStart = dayMillis(today.minusDays(15))
            val keepBackup = prev.filter { o ->
                o.id >= API_SPORTS_OFFSET && o.kickoff >= windowStart && fresh.none { sameFixture(it, o) }
            }
            _matches.value = (fresh + keepOld + keepBackup).distinctBy { it.id }
            scheduleAt = now
            liveAt = now
        } else {
            // Provider 1 unavailable -> backup provider (today's fixtures + live)
            val backup = backupToday(now) + backupLive(now)
            if (backup.isNotEmpty()) _matches.value = mergeInto(prev, backup)
            scheduleAt = now - SCHEDULE_TTL_MS + 5 * 60_000L    // retry in ~5 min
            liveAt = now
        }
    }

    private suspend fun fetchLive(now: Long) {
        val today = LocalDate.now(ZoneOffset.UTC)
        val res = keys.execute(Provider.FOOTBALL_DATA) { k ->
            api.fd.matches(k, today.minusDays(1).toString(), today.plusDays(1).toString())
        }
        val incoming = if (res != null) res.matches.orEmpty().mapNotNull { fdToMatch(it, now) } else backupLive(now)
        if (incoming.isNotEmpty()) _matches.value = mergeInto(_matches.value, incoming)
        liveAt = now
    }

    private fun dayMillis(d: LocalDate): Long = d.atStartOfDay(ZoneOffset.UTC).toInstant().toEpochMilli()

    private fun fdToMatch(raw: FdMatch, now: Long): Match? {
        val f = raw.match ?: raw
        val id = f.id ?: return null
        val kickoff = runCatching { Instant.parse(f.utcDate ?: "").toEpochMilli() }.getOrNull() ?: return null
        val st = f.status ?: return null
        val status = when (st) {
            "IN_PLAY", "LIVE", "PAUSED" -> MatchStatus.LIVE
            "FINISHED", "AWARDED" -> MatchStatus.FINISHED
            "SCHEDULED", "TIMED" -> MatchStatus.UPCOMING
            else -> return null                      // postponed / cancelled / suspended
        }
        val homeName = f.homeTeam?.name ?: return null
        val awayName = f.awayTeam?.name ?: return null
        val sc = f.score
        // 90-minute result is what bets are settled on
        val ft = if (status == MatchStatus.FINISHED) (sc?.regularTime ?: sc?.fullTime) else sc?.fullTime
        val hs = if (status == MatchStatus.UPCOMING) 0 else ft?.home ?: 0
        val aws = if (status == MatchStatus.UPCOMING) 0 else ft?.away ?: 0
        val elapsed = ((now - kickoff) / 60_000L).toInt()
        val (minute, period) = when {
            status == MatchStatus.UPCOMING -> 0 to ""
            status == MatchStatus.FINISHED -> 90 to "FT"
            st == "PAUSED" -> 45 to "HT"
            sc?.halfTime?.home == null && elapsed <= 50 -> elapsed.coerceIn(1, 45) to ""
            else -> (elapsed - 15).coerceIn(46, 90) to ""
        }
        val ht = sc?.halfTime
        val code = f.competition?.code
        val (key, national) = when (code) {
            "PL" -> "EPL" to false
            "PD" -> "La Liga" to false
            "SA" -> "Serie A" to false
            "BL1" -> "Bundesliga" to false
            "CL" -> "UCL" to false
            "WC" -> "World Cup" to true
            "EC" -> "Euro" to true
            else -> (f.competition?.name ?: "Other") to false
        }
        return Match(
            id = id, league = f.competition?.name ?: "Football", leagueKey = key, national = national,
            home = f.homeTeam?.shortName?.takeIf { it.isNotBlank() } ?: homeName,
            away = f.awayTeam?.shortName?.takeIf { it.isNotBlank() } ?: awayName,
            kickoff = kickoff, status = status, minute = minute, period = period,
            homeScore = hs, awayScore = aws,
            htHome = ht?.home ?: if (minute <= 45) hs else 0,
            htAway = ht?.away ?: if (minute <= 45) aws else 0,
            odds = emptyMap(),
            homeCrest = f.homeTeam?.crest.orEmpty(), awayCrest = f.awayTeam?.crest.orEmpty(),
            homeAlt = homeName, awayAlt = awayName,
            country = f.area?.name.orEmpty()
        )
    }

    // ------------------------------------------------------------------ API-Sports (backup)
    private suspend fun backupLive(now: Long): List<Match> {
        val res = keys.execute(Provider.API_SPORTS, quotaHit = ::asQuotaHit) { k -> api.sports.live(k, "all") }
            ?: return emptyList()
        return res.response.orEmpty().mapNotNull { asToMatch(it, now) }.filter { relevant(it) }
    }

    private suspend fun backupToday(now: Long): List<Match> {
        val day = LocalDate.now(ZoneOffset.UTC).toString()
        val res = keys.execute(Provider.API_SPORTS, quotaHit = ::asQuotaHit) { k -> api.sports.byDate(k, day) }
            ?: return emptyList()
        return res.response.orEmpty().mapNotNull { asToMatch(it, now) }.filter { relevant(it) }
    }

    private fun relevant(m: Match): Boolean =
        (m.leagueKey in MAIN_LEAGUES || m.national) &&
            !Regex("Women|U-?\\d\\d", RegexOption.IGNORE_CASE).containsMatchIn(m.league + " " + m.home + " " + m.away)

    private fun asToMatch(f: AsFixture, now: Long): Match? {
        val fx = f.fixture ?: return null
        val rawId = fx.id ?: return null
        val kickoff = (fx.timestamp ?: return null) * 1000L
        val code = fx.status?.code ?: return null
        val status = when (code) {
            "NS", "TBD" -> MatchStatus.UPCOMING
            "1H", "HT", "2H", "ET", "BT", "P", "LIVE", "INT" -> MatchStatus.LIVE
            "FT", "AET", "PEN" -> MatchStatus.FINISHED
            else -> return null
        }
        val homeName = f.teams?.home?.name ?: return null
        val awayName = f.teams?.away?.name ?: return null
        val minute = when {
            status == MatchStatus.UPCOMING -> 0
            status == MatchStatus.FINISHED -> 90
            code == "HT" -> 45
            else -> (fx.status?.elapsed ?: ((now - kickoff) / 60_000L).toInt()).coerceIn(1, 120)
        }
        val period = if (status == MatchStatus.FINISHED) "FT" else if (code == "HT") "HT" else ""
        val live = f.goals
        val ft = f.score?.fulltime
        val (hs, aws) = when {
            status == MatchStatus.UPCOMING -> 0 to 0
            status == MatchStatus.FINISHED && ft?.home != null -> (ft?.home ?: 0) to (ft?.away ?: 0)
            else -> (live?.home ?: 0) to (live?.away ?: 0)
        }
        val ht = f.score?.halftime
        val ln = f.league?.name ?: "Football"
        val c = f.league?.country ?: ""
        val bad = ln.contains("Women", true) || ln.contains("Qualif", true)
        val key = when {
            ln.contains("Premier League") && c == "England" -> "EPL"
            ln == "La Liga" && c == "Spain" -> "La Liga"
            ln == "Serie A" && c == "Italy" -> "Serie A"
            ln == "Bundesliga" && c == "Germany" -> "Bundesliga"
            ln == "UEFA Champions League" -> "UCL"
            ln.contains("World Cup") && !bad -> "World Cup"
            ln.contains("Euro Championship") && !bad -> "Euro"
            ln.contains("Africa Cup of Nations") && !bad -> "AFCON"
            else -> ln
        }
        val national = key in setOf("World Cup", "Euro", "AFCON") || ln.contains("Nations League") || ln.contains("Friendlies")
        return Match(
            id = API_SPORTS_OFFSET + rawId, league = ln, leagueKey = key, national = national,
            home = homeName, away = awayName, kickoff = kickoff, status = status, minute = minute, period = period,
            homeScore = hs, awayScore = aws,
            htHome = ht?.home ?: if (minute <= 45) hs else 0,
            htAway = ht?.away ?: if (minute <= 45) aws else 0,
            odds = emptyMap(),
            homeCrest = f.teams?.home?.logo.orEmpty(), awayCrest = f.teams?.away?.logo.orEmpty(),
            homeAlt = homeName, awayAlt = awayName, country = c
        )
    }

    // ------------------------------------------------------------------ The Odds API
    private suspend fun fetchOdds(now: Long) {
        if (oddsSports.isEmpty() || now - oddsSportsAt > 12 * 3_600_000L) {      // free call, no credits
            keys.execute(Provider.ODDS) { k -> api.odds.sports(k) }?.let { list ->
                oddsSports = list.filter { it.active != false }.mapNotNull { it.key }.filter { it.startsWith("soccer") }.toSet()
                oddsSportsAt = now
            }
        }
        var merged = _matches.value
        var any = false
        for (sport in oddsTargets(now)) {
            if (!keys.oddsBudgetOk(2)) break
            val events = keys.execute(Provider.ODDS) { k -> api.odds.odds(sport, "eu", "h2h,totals", k) } ?: continue
            merged = applyOdds(merged, events)
            any = true
        }
        oddsAt = now
        if (any) _matches.value = merged
    }

    private fun applyOdds(list: List<Match>, events: List<OddsEvent>): List<Match> {
        val prepared = events.mapNotNull { e ->
            val t = runCatching { Instant.parse(e.commenceTime ?: "").toEpochMilli() }.getOrNull() ?: return@mapNotNull null
            val h = e.homeTeam ?: return@mapNotNull null
            val a = e.awayTeam ?: return@mapNotNull null
            val o = oddsOf(e, h, a)
            if (o.isEmpty()) null else Triple(t, setOf(norm(h)) to setOf(norm(a)), o)
        }
        return list.map { m ->
            if (m.status == MatchStatus.FINISHED) return@map m
            val hk = keysOf(m.home, m.homeAlt)
            val ak = keysOf(m.away, m.awayAlt)
            val hit = prepared.firstOrNull { (t, names, _) ->
                Math.abs(t - m.kickoff) < 3 * 3_600_000L && teamEq(hk, names.first) && teamEq(ak, names.second)
            }
            if (hit == null) m else m.copy(odds = m.odds + hit.third)
        }
    }

    private fun oddsOf(e: OddsEvent, home: String, away: String): Map<String, Double> {
        val h2h = HashMap<String, MutableList<Double>>()
        val over = ArrayList<Double>()
        val under = ArrayList<Double>()
        for (b in e.bookmakers.orEmpty()) for (m in b.markets.orEmpty()) {
            when (m.key) {
                "h2h" -> for (o in m.outcomes.orEmpty()) {
                    val p = o.price ?: continue
                    val k = when (o.name) { "Draw" -> "X"; home -> "1"; away -> "2"; else -> continue }
                    h2h.getOrPut(k) { ArrayList() }.add(p)
                }
                "totals" -> for (o in m.outcomes.orEmpty()) {
                    if (o.point != 2.5) continue
                    val p = o.price ?: continue
                    if (o.name == "Over") over.add(p) else if (o.name == "Under") under.add(p)
                }
            }
        }
        fun avg(l: List<Double>) = Math.round(l.average() * 100.0) / 100.0
        val out = HashMap<String, Double>()
        val o1 = h2h["1"]; val ox = h2h["X"]; val o2 = h2h["2"]
        if (!o1.isNullOrEmpty() && !ox.isNullOrEmpty() && !o2.isNullOrEmpty()) {
            val a = avg(o1); val x = avg(ox); val b = avg(o2)
            out["1X2:1"] = a; out["1X2:X"] = x; out["1X2:2"] = b
            fun dc(p: Double) = maxOf(1.01, Math.round(p * 100.0) / 100.0)
            out["DC:1X"] = dc(1.0 / (1.0 / a + 1.0 / x))
            out["DC:X2"] = dc(1.0 / (1.0 / x + 1.0 / b))
            out["DC:12"] = dc(1.0 / (1.0 / a + 1.0 / b))
        }
        if (over.isNotEmpty() && under.isNotEmpty()) {
            out["OU:Over"] = avg(over); out["OU:Under"] = avg(under)
        }
        return out
    }

    // ------------------------------------------------------------------ name matching / merging
    private val stop = setOf("fc", "cf", "afc", "sc", "ac", "as", "ssc", "fk", "cd", "ud", "rc", "sv", "vfb", "vfl",
        "fsv", "tsg", "the", "club", "de", "calcio", "bk", "if", "sk", "1", "04", "05", "96", "09", "1899", "1846")
    private val synonyms = listOf("munchen" to "munich", "internazionale" to "inter", "parissaintgermain" to "psg",
        "koln" to "cologne", "atleticomadrid" to "atleticodemadrid")

    private fun norm(s: String): String {
        var t = Normalizer.normalize(s.lowercase(), Normalizer.Form.NFD)
            .replace(Regex("\\p{M}+"), "").replace(Regex("[^a-z0-9 ]"), " ")
            .split(" ").filter { it.isNotBlank() && it !in stop }.joinToString("")
        for ((a, b) in synonyms) t = t.replace(a, b)
        return t
    }

    private fun keysOf(vararg names: String): Set<String> = names.filter { it.isNotBlank() }.map { norm(it) }.toSet()

    private fun teamEq(a: Set<String>, b: Set<String>): Boolean = a.any { x ->
        b.any { y -> x == y || (x.length >= 5 && y.length >= 5 && (x.contains(y) || y.contains(x))) }
    }

    private fun sameFixture(a: Match, b: Match): Boolean =
        Math.abs(a.kickoff - b.kickoff) <= 3 * 3_600_000L &&
            teamEq(keysOf(a.home, a.homeAlt), keysOf(b.home, b.homeAlt)) &&
            teamEq(keysOf(a.away, a.awayAlt), keysOf(b.away, b.awayAlt))

    private fun mergeInto(existing: List<Match>, incoming: List<Match>): List<Match> {
        val out = existing.toMutableList()
        for (n in incoming) {
            val i = out.indexOfFirst { it.id == n.id }
            if (i >= 0) {
                val o = out[i]
                out[i] = n.copy(
                    odds = if (n.odds.isEmpty()) o.odds else n.odds,
                    homeCrest = n.homeCrest.ifBlank { o.homeCrest }, awayCrest = n.awayCrest.ifBlank { o.awayCrest }
                )
                continue
            }
            val j = out.indexOfFirst { sameFixture(it, n) }
            if (j >= 0) {
                val o = out[j]
                out[j] = o.copy(
                    status = n.status, minute = n.minute, period = n.period,
                    homeScore = n.homeScore, awayScore = n.awayScore, htHome = n.htHome, htAway = n.htAway,
                    homeCrest = o.homeCrest.ifBlank { n.homeCrest }, awayCrest = o.awayCrest.ifBlank { n.awayCrest }
                )
            } else out.add(n)
        }
        return out
    }

    // ------------------------------------------------------------------ settlement helper
    /** Match for a bet leg: from the list, else fetched once (old results fall out of the 30-day window). */
    suspend fun resolve(id: Int, kickoff: Long): Match? {
        find(id)?.let { return it }
        val now = System.currentTimeMillis()
        if (id in 1_500_000 until API_SPORTS_OFFSET) return generateMatch(id, now)   // bets from before live data
        if (kickoff > now) return null
        if (now - (resolveTried[id] ?: 0L) < 30 * 60_000L) return null
        resolveTried[id] = now
        return if (id < API_SPORTS_OFFSET) {
            keys.execute(Provider.FOOTBALL_DATA) { k -> api.fd.match(id, k) }?.let { fdToMatch(it, now) }
        } else {
            keys.execute(Provider.API_SPORTS, quotaHit = ::asQuotaHit) { k -> api.sports.byId(k, id - API_SPORTS_OFFSET) }
                ?.response?.firstOrNull()?.let { asToMatch(it, now) }
        }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/data/LegacyFixtures.kt`

```kotlin
package com.pitchpulse.app.data

import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import java.time.LocalDate
import java.time.ZoneId
import kotlin.random.Random

private class League(val key: String, val name: String, val national: Boolean, val teams: List<String>)

private val LEAGUES = listOf(
    League("EPL", "Premier League", false, listOf("Arsenal", "Chelsea", "Liverpool", "Man City", "Man United", "Tottenham", "Newcastle", "Aston Villa", "Brighton", "West Ham")),
    League("La Liga", "La Liga", false, listOf("Real Madrid", "Barcelona", "Atletico Madrid", "Sevilla", "Valencia", "Villarreal", "Real Sociedad", "Athletic Club")),
    League("Serie A", "Serie A", false, listOf("Juventus", "Inter", "AC Milan", "Napoli", "Roma", "Lazio", "Atalanta", "Fiorentina")),
    League("Bundesliga", "Bundesliga", false, listOf("Bayern Munich", "Dortmund", "Leverkusen", "RB Leipzig", "Frankfurt", "Stuttgart", "Freiburg", "Wolfsburg")),
    League("UCL", "UEFA Champions League", false, listOf("Real Madrid", "Man City", "Bayern Munich", "PSG", "Barcelona", "Inter", "Arsenal", "Benfica", "Porto", "Napoli")),
    League("World Cup", "World Cup", true, listOf("Brazil", "Argentina", "France", "England", "Germany", "Spain", "Portugal", "Netherlands", "Morocco", "Japan")),
    League("Euro", "European Championship", true, listOf("France", "Spain", "England", "Italy", "Germany", "Portugal", "Netherlands", "Croatia", "Belgium", "Denmark")),
    League("AFCON", "Africa Cup of Nations", true, listOf("Ivory Coast", "Nigeria", "Senegal", "Egypt", "Ghana", "Morocco", "Cameroon", "Algeria", "Zambia", "Mali"))
)

private const val SLOTS = 12

private class Goal(val minute: Int, val home: Boolean)

private fun dayStartMillis(epochDay: Long): Long =
    LocalDate.ofEpochDay(epochDay).atStartOfDay(ZoneId.systemDefault()).toInstant().toEpochMilli()

/**
 * Legacy generator, kept ONLY to settle old bets placed before live data: the same id always gives the same teams, goals and base odds,
 * only the clock/odds drift with time. Replace this with a real API call later.
 */
fun generateMatch(id: Int, now: Long): Match {
    val day = (id / 100).toLong()
    val slot = id % 100
    val r = java.util.Random(id.toLong() * 7919L + 13L)
    val lg = LEAGUES[((day + slot) % LEAGUES.size).toInt()]
    val n = lg.teams.size
    val hi = r.nextInt(n)
    val ai = (hi + 1 + r.nextInt(n - 1)) % n
    val kickoff = dayStartMillis(day) + (360L + slot * 90L) * 60_000L
    val s = r.nextDouble()
    val x = r.nextDouble()
    val goalsCount = when {
        x < 0.08 -> 0; x < 0.25 -> 1; x < 0.50 -> 2; x < 0.72 -> 3; x < 0.88 -> 4; x < 0.96 -> 5; else -> 6
    }
    val goals = List(goalsCount) { Goal(1 + r.nextInt(90), r.nextDouble() < 0.35 + 0.3 * s) }.sortedBy { it.minute }

    val rawH = 0.20 + 0.50 * s
    val rawA = 0.20 + 0.45 * (1 - s)
    val rawD = 0.25
    val sum = rawH + rawA + rawD
    val pH = rawH / sum
    val pA = rawA / sum
    val pD = rawD / sum
    val pOver = 0.42 + 0.22 * r.nextDouble()
    val pYes = 0.45 + 0.20 * r.nextDouble()

    val elapsed = ((now - kickoff) / 60_000L).toInt()
    val (status, minute, period) = when {
        elapsed < 0 -> Triple(MatchStatus.UPCOMING, 0, "")
        elapsed < 45 -> Triple(MatchStatus.LIVE, maxOf(elapsed, 1), "")
        elapsed < 60 -> Triple(MatchStatus.LIVE, 45, "HT")
        elapsed < 105 -> Triple(MatchStatus.LIVE, elapsed - 15, "")
        else -> Triple(MatchStatus.FINISHED, 90, "FT")
    }
    val hs = goals.count { it.home && it.minute <= minute }
    val aws = goals.count { !it.home && it.minute <= minute }
    val m1 = minOf(minute, 45)
    val hh = goals.count { it.home && it.minute <= m1 }
    val ha = goals.count { !it.home && it.minute <= m1 }

    val j = if (status == MatchStatus.FINISHED) 1.0 else 1.0 + 0.025 * Math.sin((now / 60_000.0 + id) * 0.37)
    fun o(p: Double): Double = maxOf(1.01, Math.round(0.93 / p * j * 100.0) / 100.0)

    val odds = mapOf(
        "1X2:1" to o(pH), "1X2:X" to o(pD), "1X2:2" to o(pA),
        "OU:Over" to o(pOver), "OU:Under" to o(1 - pOver),
        "BTTS:Yes" to o(pYes), "BTTS:No" to o(1 - pYes),
        "DC:1X" to o(pH + pD), "DC:X2" to o(pD + pA), "DC:12" to o(pH + pA)
    )
    return Match(
        id = id, league = lg.name, leagueKey = lg.key, national = lg.national,
        home = lg.teams[hi], away = lg.teams[ai], kickoff = kickoff,
        status = status, minute = minute, period = period,
        homeScore = hs, awayScore = aws, htHome = hh, htAway = ha, odds = odds
    )
}


```

## `app/src/main/java/com/pitchpulse/app/data/Model.kt`

```kotlin
package com.pitchpulse.app.data

enum class MatchStatus { UPCOMING, LIVE, FINISHED }

data class Match(
    val id: Int,
    val league: String,
    val leagueKey: String,
    val national: Boolean,
    val home: String,
    val away: String,
    val kickoff: Long,
    val status: MatchStatus,
    val minute: Int,
    val period: String,        // "" | "HT" | "FT"
    val homeScore: Int,
    val awayScore: Int,
    val htHome: Int,
    val htAway: Int,
    val odds: Map<String, Double>,
    val homeCrest: String = "",
    val awayCrest: String = "",
    val homeAlt: String = "",     // full club name, used to match bookmaker names
    val awayAlt: String = "",
    val country: String = ""
)

data class Pick(val matchId: Int, val market: String, val sel: String)
data class SlipItem(val pick: Pick, val match: Match, val odds: Double)
data class BetWithLegs(val bet: BetEntity, val legs: List<BetLegEntity>)

fun oddsKey(market: String, sel: String) = "$market:$sel"

fun pickLabel(market: String, sel: String, home: String, away: String): String = when (market) {
    "1X2" -> "Match result. " + when (sel) { "1" -> home; "2" -> away; else -> "Draw" }
    "OU" -> "Total. $sel (2.5)"
    "BTTS" -> "Both teams to score. $sel"
    else -> "Double Chance. $sel"
}

/** true = won, false = lost, null = still pending */
fun evaluate(market: String, sel: String, h: Int, a: Int, finished: Boolean): Boolean? {
    val total = h + a
    return when (market) {
        "OU" -> if (sel == "Over") {
            if (total > 2) true else if (finished) false else null
        } else {
            if (total > 2) false else if (finished) true else null
        }
        "BTTS" -> {
            val both = h > 0 && a > 0
            if (sel == "Yes") {
                if (both) true else if (finished) false else null
            } else {
                if (both) false else if (finished) true else null
            }
        }
        else -> if (!finished) null else {
            val r = if (h > a) "1" else if (h < a) "2" else "X"
            when (sel) {
                "1", "X", "2" -> sel == r
                "1X" -> r != "2"
                "X2" -> r != "1"
                else -> r != "X"
            }
        }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/BetDetailsScreen.kt`

```kotlin
package com.pitchpulse.app.ui

import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.CheckCircle
import androidx.compose.material.icons.filled.Close
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.pitchpulse.app.data.BetLegEntity
import com.pitchpulse.app.ui.theme.LocalPalette

@Composable
fun BetDetailsScreen(vm: MainViewModel, betId: Long, onBack: () -> Unit) {
    val p = LocalPalette.current
    val bets by vm.bets.collectAsState()
    val ms by vm.matches.collectAsState()
    val bw = bets.find { it.bet.id == betId }

    Column(Modifier.fillMaxSize().background(p.bg)) {
        DetailsTopBar("Bet details", onBack, more = true)
        if (bw == null) return@Column
        val bet = bw.bet
        val won = bet.status == "Paid out"
        val done = bw.legs.count { it.result != "Pending" }
        val shape = RoundedCornerShape(12.dp)

        LazyColumn(
            contentPadding = PaddingValues(12.dp, 12.dp, 12.dp, 32.dp),
            verticalArrangement = Arrangement.spacedBy(10.dp)
        ) {
            item {
                Column(Modifier.fillMaxWidth().clip(shape).background(p.card).border(1.dp, p.border, shape).padding(14.dp)) {
                    Row(verticalAlignment = Alignment.CenterVertically) {
                        Box {
                            Box(
                                Modifier.size(46.dp).clip(CircleShape).background(p.chip),
                                contentAlignment = Alignment.Center
                            ) { Text("⚽", fontSize = 22.sp) }
                            Icon(
                                if (bet.status == "Lost") Icons.Filled.Close else Icons.Filled.CheckCircle,
                                null, tint = statusColor(p, bet.status),
                                modifier = Modifier.align(Alignment.BottomEnd).size(18.dp)
                                    .background(p.card, CircleShape)
                            )
                        }
                        Spacer(Modifier.width(12.dp))
                        Column {
                            Text(fmtDateTime(bet.placedAt), color = p.sub, fontSize = 12.sp)
                            Text(bet.type, fontWeight = FontWeight.Bold, fontSize = 18.sp)
                            Text("№ ${bet.ticket}", color = p.sub, fontSize = 11.sp, fontWeight = FontWeight.Bold)
                        }
                    }
                    if (bet.type == "Accumulator") {
                        Spacer(Modifier.height(12.dp))
                        Row {
                            Text("Events: ${bw.legs.size}", fontWeight = FontWeight.Bold, fontSize = 13.sp, modifier = Modifier.weight(1f))
                            Text("$done of ${bw.legs.size} completed", fontWeight = FontWeight.Bold, fontSize = 13.sp)
                        }
                    }
                    Spacer(Modifier.height(12.dp))
                    InfoRow("Odds", fmtOdds(bet.totalOdds))
                    InfoRow("Bet", money(bet.stake, bet.currency))
                    InfoRow(if (won) "Payout" else "Potential returns", money(bet.payout, bet.currency))
                    if (won) {
                        val tax = Math.round((bet.payout - bet.stake).coerceAtLeast(0.0) * 0.15 * 100.0) / 100.0
                        InfoRow("Withholding Tax 15%", money(tax, bet.currency))
                        InfoRow("Extra cash", money(tax, bet.currency))
                    }
                    if (won) InfoRow("Winnings", money(bet.payout, bet.currency), valueColor = p.win)
                    Row(Modifier.fillMaxWidth().padding(vertical = 5.dp), verticalAlignment = Alignment.CenterVertically) {
                        Text("Status:", color = p.sub, fontSize = 14.sp, modifier = Modifier.weight(1f))
                        StatusValue(bet.status)
                    }
                }
            }
            items(bw.legs, key = { it.id }) { leg ->
                val mt = ms.find { it.id == leg.matchId }
                LegCard(leg, mt?.homeCrest.orEmpty(), mt?.awayCrest.orEmpty())
            }
        }
    }
}

@Composable
private fun InfoRow(label: String, value: String, valueColor: Color = LocalPalette.current.ink) {
    val p = LocalPalette.current
    Row(Modifier.fillMaxWidth().padding(vertical = 5.dp)) {
        Text("$label:", color = p.sub, fontSize = 14.sp, modifier = Modifier.weight(1f))
        Text(value, color = valueColor, fontWeight = FontWeight.Bold, fontSize = 14.sp)
    }
}

@Composable
private fun StatusValue(status: String) {
    val p = LocalPalette.current
    val c = statusColor(p, status)
    Row(verticalAlignment = Alignment.CenterVertically) {
        when (status) {
            "Paid out", "Won" -> Icon(Icons.Filled.CheckCircle, null, tint = c, modifier = Modifier.size(18.dp))
            "Lost" -> Icon(Icons.Filled.Close, null, tint = c, modifier = Modifier.size(18.dp))
            else -> {}
        }
        if (status == "Paid out" || status == "Won" || status == "Lost") Spacer(Modifier.width(6.dp))
        Text(if (status == "Pending") "Accepted" else status, color = c, fontWeight = FontWeight.Bold, fontSize = 14.sp)
    }
}

@Composable
private fun LegCard(leg: BetLegEntity, homeUrl: String, awayUrl: String) {
    val p = LocalPalette.current
    val shape = RoundedCornerShape(12.dp)
    val notStarted = leg.kickoff > System.currentTimeMillis()
    Column(Modifier.fillMaxWidth().clip(shape).background(p.card).border(1.dp, p.border, shape).padding(14.dp)) {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("⚽", fontSize = 18.sp)
            Spacer(Modifier.width(10.dp))
            Column {
                Text("Football. ${leg.leagueName}", fontSize = 13.sp, fontWeight = FontWeight.SemiBold)
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Text(fmtDateTime(leg.kickoff), color = p.sub, fontSize = 12.sp)
                    if (leg.isLive) {
                        Spacer(Modifier.width(8.dp)); LiveBadge()
                    }
                }
            }
        }
        Spacer(Modifier.height(14.dp))
        Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
            Text(leg.home, Modifier.weight(1f), textAlign = TextAlign.End, fontWeight = FontWeight.SemiBold, fontSize = 13.sp, maxLines = 2)
            Spacer(Modifier.width(8.dp))
            Crest(leg.home, 34.dp, homeUrl)
            Text(
                if (notStarted) "VS" else "${leg.homeScore} : ${leg.awayScore}",
                fontWeight = FontWeight.Bold, fontSize = 22.sp, modifier = Modifier.padding(horizontal = 10.dp)
            )
            Crest(leg.away, 34.dp, awayUrl)
            Spacer(Modifier.width(8.dp))
            Text(leg.away, Modifier.weight(1f), fontWeight = FontWeight.SemiBold, fontSize = 13.sp, maxLines = 2)
        }
        if (!notStarted && leg.minute >= 45) {
            Spacer(Modifier.height(8.dp))
            Text(
                "${leg.homeScore}:${leg.awayScore} (${leg.htHome}:${leg.htAway}, ${leg.homeScore - leg.htHome}:${leg.awayScore - leg.htAway})",
                color = p.sub, fontSize = 11.sp, textAlign = TextAlign.Center, modifier = Modifier.fillMaxWidth()
            )
        }
        if (leg.isLive) {
            Spacer(Modifier.height(8.dp))
            Row(Modifier.fillMaxWidth()) {
                Text("LIVE", color = p.sub, fontSize = 12.sp, modifier = Modifier.weight(1f))
                Text("${leg.minute} min played", fontWeight = FontWeight.Bold, fontSize = 12.sp)
            }
        }
        Spacer(Modifier.height(10.dp))
        HorizontalDivider(color = p.border)
        Spacer(Modifier.height(10.dp))
        Row(Modifier.fillMaxWidth()) {
            Text(leg.label, fontWeight = FontWeight.Bold, fontSize = 13.sp, modifier = Modifier.weight(1f))
            Text(fmtOdds(leg.odds), fontWeight = FontWeight.Bold, fontSize = 13.sp)
        }
        Spacer(Modifier.height(8.dp))
        Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
            Text("Status:", color = p.sub, fontSize = 13.sp, modifier = Modifier.weight(1f))
            StatusValue(leg.result)
        }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/BetHistoryScreen.kt`

```kotlin
package com.pitchpulse.app.ui

import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.pitchpulse.app.data.BetWithLegs
import com.pitchpulse.app.ui.theme.LocalPalette
import com.pitchpulse.app.ui.theme.Palette

fun statusColor(p: Palette, status: String): Color = when (status) {
    "Paid out", "Won" -> p.win
    "Lost" -> p.live
    "Live" -> p.amber
    "Accepted", "Pending" -> p.primary
    else -> p.sub
}

@Composable
fun BetHistoryScreen(
    vm: MainViewModel, balance: String, dark: Boolean,
    onWallet: () -> Unit, onTheme: () -> Unit, onOpen: (Long) -> Unit
) {
    val p = LocalPalette.current
    val bets by vm.bets.collectAsState()
    var f by rememberSaveable { mutableStateOf("All") }
    val list = bets.filter {
        when (f) {
            "All" -> true
            "Active" -> it.bet.status == "Accepted" || it.bet.status == "Live"
            else -> it.bet.status == f
        }
    }
    Column(Modifier.fillMaxSize().background(p.bg)) {
        AppTopBar(balance, dark, onWallet, onTheme)
        LazyRow(
            contentPadding = PaddingValues(horizontal = 12.dp, vertical = 10.dp),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(listOf("All", "Active", "Paid out", "Lost")) { c -> PillChip(c, f == c) { f = c } }
        }
        if (list.isEmpty()) {
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                Text("No bets yet", color = p.sub)
            }
        } else {
            LazyColumn(
                contentPadding = PaddingValues(12.dp, 4.dp, 12.dp, 24.dp),
                verticalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                items(list, key = { it.bet.id }) { b -> BetCard(b) { onOpen(b.bet.id) } }
            }
        }
    }
}

@Composable
private fun BetCard(b: BetWithLegs, onClick: () -> Unit) {
    val p = LocalPalette.current
    val shape = RoundedCornerShape(12.dp)
    val bet = b.bet
    val win = bet.status == "Paid out"
    Column(
        Modifier.fillMaxWidth().clip(shape).background(p.card).border(1.dp, p.border, shape)
            .clickable(onClick = onClick).padding(14.dp)
    ) {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Column(Modifier.weight(1f)) {
                Text(fmtDateTime(bet.placedAt), color = p.sub, fontSize = 12.sp)
                Text(bet.type, fontWeight = FontWeight.Bold, fontSize = 16.sp)
                Text("№ ${bet.ticket}", color = p.sub, fontSize = 11.sp, fontWeight = FontWeight.SemiBold)
            }
            Text(
                bet.status, color = statusColor(p, bet.status), fontWeight = FontWeight.Bold, fontSize = 13.sp,
                modifier = Modifier.clip(RoundedCornerShape(20.dp))
                    .background(statusColor(p, bet.status).copy(alpha = 0.12f))
                    .padding(horizontal = 12.dp, vertical = 6.dp)
            )
        }
        if (bet.type == "Accumulator") {
            Spacer(Modifier.height(4.dp))
            Text("Number of events: ${b.legs.size}", color = p.sub, fontSize = 12.sp)
        }
        Spacer(Modifier.height(10.dp))
        HorizontalDivider(color = p.border)
        Spacer(Modifier.height(10.dp))
        Row(Modifier.fillMaxWidth()) {
            Cell("Odds", fmtOdds(bet.totalOdds), p.ink, Modifier.weight(1f))
            Cell("Stake", money(bet.stake, bet.currency), p.ink, Modifier.weight(1f))
            Cell(
                if (win) "Winnings" else "Payout",
                money(bet.payout, bet.currency),
                if (win) p.win else p.ink, Modifier.weight(1f)
            )
        }
    }
}

@Composable
private fun Cell(label: String, value: String, color: Color, modifier: Modifier) {
    val p = LocalPalette.current
    Column(modifier) {
        Text(label, color = p.sub, fontSize = 11.sp)
        Text(value, color = color, fontWeight = FontWeight.Bold, fontSize = 14.sp)
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/BetSlipSheet.kt`

```kotlin
package com.pitchpulse.app.ui

import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.pitchpulse.app.data.pickLabel
import com.pitchpulse.app.ui.theme.LocalPalette
import kotlinx.coroutines.launch

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun BetSlipSheet(vm: MainViewModel, onDismiss: () -> Unit, onPlaced: () -> Unit) {
    val p = LocalPalette.current
    val items by vm.slipItems.collectAsState()
    val s by vm.settings.collectAsState()
    val scope = rememberCoroutineScope()
    var stake by rememberSaveable { mutableStateOf("") }
    var error by remember { mutableStateOf<String?>(null) }
    val total = items.fold(1.0) { a, i -> a * i.odds }
    val st = stake.toDoubleOrNull() ?: 0.0

    LaunchedEffect(items.isEmpty()) { if (items.isEmpty()) onDismiss() }

    ModalBottomSheet(onDismissRequest = onDismiss, containerColor = p.card, contentColor = p.ink) {
        Column(
            Modifier.padding(horizontal = 16.dp).padding(bottom = 24.dp)
                .verticalScroll(rememberScrollState())
        ) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Text("Bet slip", fontWeight = FontWeight.Bold, fontSize = 18.sp, modifier = Modifier.weight(1f))
                Text(
                    if (items.size <= 1) "Single" else "Accumulator (${items.size})",
                    color = p.primary, fontWeight = FontWeight.SemiBold, fontSize = 13.sp,
                    modifier = Modifier.clip(RoundedCornerShape(20.dp)).background(p.chip)
                        .padding(horizontal = 12.dp, vertical = 6.dp)
                )
            }
            Spacer(Modifier.height(12.dp))
            items.forEach { i ->
                Row(
                    Modifier.fillMaxWidth().padding(vertical = 8.dp),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Column(Modifier.weight(1f)) {
                        Text("${i.match.home} - ${i.match.away}", fontWeight = FontWeight.SemiBold, fontSize = 14.sp)
                        Text(
                            pickLabel(i.pick.market, i.pick.sel, i.match.home, i.match.away),
                            color = p.sub, fontSize = 12.sp
                        )
                    }
                    Text(fmtOdds(i.odds), color = p.primary, fontWeight = FontWeight.Bold, fontSize = 15.sp)
                    Text(
                        "✕", color = p.sub, fontSize = 16.sp,
                        modifier = Modifier.clip(RoundedCornerShape(8.dp))
                            .clickable { vm.removePick(i.match.id) }.padding(10.dp)
                    )
                }
                HorizontalDivider(color = p.border)
            }
            Spacer(Modifier.height(12.dp))
            Row {
                Text("Total odds", color = p.sub, modifier = Modifier.weight(1f))
                Text(fmtOdds(total), fontWeight = FontWeight.Bold)
            }
            Spacer(Modifier.height(12.dp))
            OutlinedTextField(
                value = stake,
                onValueChange = { v -> stake = v.filter { it.isDigit() || it == '.' }; error = null },
                label = { Text("Stake (${s.currency})") }, singleLine = true,
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
                modifier = Modifier.fillMaxWidth()
            )
            Spacer(Modifier.height(8.dp))
            Row(horizontalArrangement = Arrangement.spacedBy(6.dp)) {
                listOf(100, 500, 1000, 5000).forEach { v ->
                    PillChip("+${fmtNum(v.toDouble())}", false) {
                        stake = fmtPlain(st + v); error = null
                    }
                }
                PillChip("Max", false) { stake = fmtPlain(s.balance); error = null }
            }
            Spacer(Modifier.height(14.dp))
            Row {
                Text("Potential payout", color = p.sub, modifier = Modifier.weight(1f))
                Text(money(st * total, s.currency), color = p.win, fontWeight = FontWeight.Bold)
            }
            error?.let {
                Spacer(Modifier.height(8.dp))
                Text(it, color = p.live, fontSize = 13.sp)
            }
            Spacer(Modifier.height(14.dp))
            Box(
                Modifier.fillMaxWidth().clip(RoundedCornerShape(12.dp)).background(p.win)
                    .clickable {
                        scope.launch {
                            val e = vm.placeBet(st)
                            if (e == null) onPlaced() else error = e
                        }
                    }.padding(vertical = 14.dp),
                contentAlignment = Alignment.Center
            ) {
                Text("Place a bet", color = Color.White, fontWeight = FontWeight.Bold, fontSize = 16.sp)
            }
        }
    }
}

private fun fmtPlain(v: Double): String =
    if (v % 1.0 == 0.0) v.toLong().toString() else (Math.round(v * 100.0) / 100.0).toString()

```

## `app/src/main/java/com/pitchpulse/app/ui/Components.kt`

```kotlin
package com.pitchpulse.app.ui

import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.MoreVert
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import coil.compose.AsyncImage
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.TextUnit
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.pitchpulse.app.ui.theme.LocalPalette

@Composable
fun Crest(name: String, size: Dp = 36.dp, url: String = "") {
    val p = LocalPalette.current
    var failed by remember(url) { mutableStateOf(false) }
    if (url.isBlank() || failed) {
        // clean football shield fallback
        Box(
            Modifier.size(size).clip(
                RoundedCornerShape(topStart = 6.dp, topEnd = 6.dp, bottomStart = size / 2, bottomEnd = size / 2)
            ).background(p.chip).border(
                1.dp, p.border,
                RoundedCornerShape(topStart = 6.dp, topEnd = 6.dp, bottomStart = size / 2, bottomEnd = size / 2)
            ),
            contentAlignment = Alignment.Center
        ) { Text("⚽", fontSize = (size.value * 0.5f).sp) }
    } else {
        AsyncImage(
            model = url, contentDescription = name,
            contentScale = ContentScale.Fit,
            onError = { failed = true },
            modifier = Modifier.size(size)
        )
    }
}

@Composable
fun LiveBadge() {
    val p = LocalPalette.current
    Text(
        "Live", color = Color.White, fontSize = 10.sp, fontWeight = FontWeight.Bold,
        modifier = Modifier.clip(RoundedCornerShape(4.dp)).background(p.live)
            .padding(horizontal = 6.dp, vertical = 2.dp)
    )
}

@Composable
fun PillChip(text: String, selected: Boolean, onClick: () -> Unit) {
    val p = LocalPalette.current
    val shape = RoundedCornerShape(20.dp)
    Text(
        text, color = if (selected) p.onPrimary else p.ink, fontSize = 13.sp, fontWeight = FontWeight.Medium,
        modifier = Modifier.clip(shape).background(if (selected) p.primary else p.card)
            .border(1.dp, if (selected) p.primary else p.border, shape)
            .clickable(onClick = onClick).padding(horizontal = 14.dp, vertical = 8.dp)
    )
}

@Composable
fun OddsPill(
    label: String, odds: Double?, selected: Boolean, enabled: Boolean,
    modifier: Modifier = Modifier, onClick: () -> Unit
) {
    val p = LocalPalette.current
    val fg = if (selected) p.onPrimary else p.ink
    Row(
        modifier.clip(RoundedCornerShape(8.dp))
            .background(if (selected) p.primary else p.chip)
            .clickable(enabled = enabled && odds != null, onClick = onClick)
            .padding(horizontal = 10.dp, vertical = 10.dp),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(label, color = if (selected) fg else p.sub, fontSize = 12.sp)
        Text(odds?.let { fmtOdds(it) } ?: "-", color = fg, fontWeight = FontWeight.Bold, fontSize = 13.sp)
    }
}

@Composable
fun ScoreRow(
    home: String, away: String, score: String, crest: Dp = 40.dp, scoreSize: TextUnit = 24.sp,
    homeUrl: String = "", awayUrl: String = ""
) {
    Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
        Column(Modifier.weight(1f), horizontalAlignment = Alignment.CenterHorizontally) {
            Crest(home, crest, homeUrl)
            Spacer(Modifier.height(4.dp))
            Text(home, fontSize = 13.sp, fontWeight = FontWeight.SemiBold, textAlign = TextAlign.Center, maxLines = 2)
        }
        Text(score, fontSize = scoreSize, fontWeight = FontWeight.Bold, modifier = Modifier.padding(horizontal = 8.dp))
        Column(Modifier.weight(1f), horizontalAlignment = Alignment.CenterHorizontally) {
            Crest(away, crest, awayUrl)
            Spacer(Modifier.height(4.dp))
            Text(away, fontSize = 13.sp, fontWeight = FontWeight.SemiBold, textAlign = TextAlign.Center, maxLines = 2)
        }
    }
}

@Composable
fun AppTopBar(balance: String, dark: Boolean, onWallet: () -> Unit, onTheme: () -> Unit) {
    val p = LocalPalette.current
    Column(Modifier.background(p.card)) {
        Row(
            Modifier.fillMaxWidth().padding(horizontal = 16.dp, vertical = 10.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text("Pitch", fontSize = 20.sp, fontWeight = FontWeight.ExtraBold)
            Text("Pulse", fontSize = 20.sp, fontWeight = FontWeight.ExtraBold, color = p.primary)
            Spacer(Modifier.weight(1f))
            Text(
                balance, fontWeight = FontWeight.Bold, fontSize = 14.sp, color = p.primary,
                modifier = Modifier.clip(RoundedCornerShape(20.dp)).background(p.chip)
                    .clickable(onClick = onWallet).padding(horizontal = 14.dp, vertical = 8.dp)
            )
            Spacer(Modifier.width(10.dp))
            Text(
                if (dark) "☀" else "☾", fontSize = 20.sp,
                modifier = Modifier.clip(CircleShape).clickable(onClick = onTheme).padding(8.dp)
            )
        }
        HorizontalDivider(color = p.border)
    }
}

@Composable
fun DetailsTopBar(title: String, onBack: () -> Unit, more: Boolean = false) {
    val p = LocalPalette.current
    Column(Modifier.background(p.card)) {
        Row(Modifier.fillMaxWidth().padding(horizontal = 4.dp, vertical = 6.dp), verticalAlignment = Alignment.CenterVertically) {
            IconButton(onClick = onBack) {
                Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back", tint = p.ink)
            }
            Text(title, Modifier.weight(1f), textAlign = TextAlign.Center, fontWeight = FontWeight.SemiBold, fontSize = 16.sp)
            Box(Modifier.size(48.dp), contentAlignment = Alignment.Center) {
                if (more) Icon(Icons.Filled.MoreVert, contentDescription = null, tint = p.ink)
            }
        }
        HorizontalDivider(color = p.border)
    }
}

@Composable
fun WalletDialog(balance: Double, currency: String, onSave: (Double, String) -> Unit, onDismiss: () -> Unit) {
    val p = LocalPalette.current
    var text by remember {
        mutableStateOf(if (balance % 1.0 == 0.0) balance.toLong().toString() else balance.toString())
    }
    var cur by remember { mutableStateOf(currency) }
    AlertDialog(
        onDismissRequest = onDismiss,
        containerColor = p.card, titleContentColor = p.ink, textContentColor = p.ink,
        title = { Text("Wallet") },
        text = {
            Column {
                OutlinedTextField(
                    value = text,
                    onValueChange = { v -> text = v.filter { it.isDigit() || it == '.' } },
                    label = { Text("Balance") }, singleLine = true,
                    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal)
                )
                Spacer(Modifier.height(12.dp))
                Text("Currency", color = p.sub, fontSize = 12.sp)
                Spacer(Modifier.height(6.dp))
                Row(horizontalArrangement = Arrangement.spacedBy(6.dp)) {
                    listOf("K", "₦", "৳", "$", "€").forEach { c ->
                        PillChip(c, cur == c) { cur = c }
                    }
                }
            }
        },
        confirmButton = { TextButton(onClick = { onSave(text.toDoubleOrNull() ?: balance, cur) }) { Text("Save") } },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Cancel") } }
    )
}

```

## `app/src/main/java/com/pitchpulse/app/ui/Format.kt`

```kotlin
package com.pitchpulse.app.ui

import java.text.SimpleDateFormat
import java.time.Instant
import java.time.LocalDate
import java.time.ZoneId
import java.util.Date
import java.util.Locale

fun fmtNum(v: Double): String {
    val r = Math.round(v * 100.0) / 100.0
    val s = if (r % 1.0 == 0.0) String.format(Locale.US, "%,d", r.toLong())
    else String.format(Locale.US, "%,.2f", r)
    return s.replace(',', ' ')
}

fun money(v: Double, cur: String) = "${fmtNum(v)} $cur"

fun fmtOdds(d: Double): String {
    val s = String.format(Locale.US, "%.3f", d)
    return if (s.endsWith("0")) s.dropLast(1) else s
}

private fun sdf(pattern: String) = SimpleDateFormat(pattern, Locale.US)

fun fmtDateTime(ms: Long): String = sdf("dd.MM.yyyy (HH:mm)").format(Date(ms))
fun fmtTime(ms: Long): String = sdf("HH:mm").format(Date(ms))

fun dayLabel(ms: Long): String {
    val day = Instant.ofEpochMilli(ms).atZone(ZoneId.systemDefault()).toLocalDate()
    return when (day.toEpochDay() - LocalDate.now().toEpochDay()) {
        0L -> "Today"
        1L -> "Tomorrow"
        -1L -> "Yesterday"
        else -> sdf("EEE, dd MMM").format(Date(ms))
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/MainViewModel.kt`

```kotlin
package com.pitchpulse.app.ui

import android.app.Application
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import com.pitchpulse.app.data.*
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlin.random.Random

class MainViewModel(app: Application) : AndroidViewModel(app) {
    private val dao = AppDatabase.get(app).betDao()
    val repo = FootballRepository(dao)
    private val mutex = Mutex()

    private val clock = flow {
        while (true) {
            emit(System.currentTimeMillis())
            delay(30_000L)
        }
    }

    /** Live minute keeps moving between the 60 s fetches. */
    val matches: StateFlow<List<Match>> = combine(repo.matches, clock) { ms, now ->
        val since = if (repo.lastLiveAt == 0L) 0 else ((now - repo.lastLiveAt) / 60_000L).toInt().coerceAtLeast(0)
        ms.map { m ->
            if (m.status == MatchStatus.LIVE && m.period != "HT" && m.minute in 1..89) {
                val cap = if (m.minute <= 45) 45 else 90
                m.copy(minute = minOf(cap, m.minute + since))
            } else m
        }
    }.stateIn(viewModelScope, SharingStarted.Eagerly, emptyList())

    val settings: StateFlow<SettingsEntity> = dao.settingsFlow()
        .map { it ?: SettingsEntity() }
        .stateIn(viewModelScope, SharingStarted.Eagerly, SettingsEntity())

    val bets: StateFlow<List<BetWithLegs>> = combine(dao.betsFlow(), dao.legsFlow()) { b, l ->
        val grouped = l.groupBy { it.betId }
        b.map { BetWithLegs(it, grouped[it.id].orEmpty()) }
    }.stateIn(viewModelScope, SharingStarted.Eagerly, emptyList())

    val slip = MutableStateFlow<List<Pick>>(emptyList())
    val filter = MutableStateFlow("All")

    private val _refreshing = MutableStateFlow(false)
    val refreshing: StateFlow<Boolean> = _refreshing.asStateFlow()
    private var ticker: Job? = null

    val slipItems: StateFlow<List<SlipItem>> = combine(slip, matches) { picks, ms ->
        picks.mapNotNull { p ->
            val m = ms.find { it.id == p.matchId } ?: return@mapNotNull null
            val o = m.odds[oddsKey(p.market, p.sel)] ?: return@mapNotNull null
            SlipItem(p, m, o)
        }
    }.stateIn(viewModelScope, SharingStarted.Eagerly, emptyList())

    init {
        viewModelScope.launch {
            dao.ensureSettings(SettingsEntity())
            repo.loadCache()          // cached matches appear instantly
        }
        // every time scores change, pending bets are re-evaluated
        viewModelScope.launch { repo.matches.collect { settle() } }
    }

    // ---------------------------------------------------------------- live updates
    /** ON_RESUME: fetch right away, then poll silently every 60 s while the app is on screen. */
    fun onResume() {
        if (ticker?.isActive == true) return
        ticker = viewModelScope.launch {
            repo.sync()
            while (isActive) {
                delay(60_000L)
                repo.sync()           // live scores each minute; odds only when due (3 min + daily budget)
            }
        }
    }

    fun onPause() {
        ticker?.cancel()
        ticker = null
    }

    fun pullRefresh() {
        viewModelScope.launch {
            _refreshing.value = true
            try { repo.sync(force = true) } finally { _refreshing.value = false }
        }
    }

    // ---------------------------------------------------------------- slip / wallet
    fun togglePick(m: Match, market: String, sel: String) {
        if (m.status == MatchStatus.FINISHED || m.odds[oddsKey(market, sel)] == null) return
        slip.update { list ->
            val ex = list.find { it.matchId == m.id }
            when {
                ex != null && ex.market == market && ex.sel == sel -> list - ex
                ex != null -> list.map { if (it.matchId == m.id) Pick(m.id, market, sel) else it }
                else -> list + Pick(m.id, market, sel)
            }
        }
    }

    fun removePick(matchId: Int) = slip.update { list -> list.filter { it.matchId != matchId } }

    fun setWallet(balance: Double, currency: String) {
        viewModelScope.launch { dao.setWallet(balance, currency) }
    }

    fun toggleTheme() {
        viewModelScope.launch { dao.setDark(!settings.value.dark) }
    }

    /** Returns an error text, or null when the bet was placed. */
    suspend fun placeBet(stake: Double): String? {
        val items = slipItems.value
        val s = settings.value
        if (items.isEmpty()) return "Your bet slip is empty"
        if (stake <= 0.0) return "Enter your stake"
        if (stake > s.balance) return "Insufficient balance"
        if (items.any { it.match.status == MatchStatus.FINISHED }) return "Some events have already finished"

        val total = items.fold(1.0) { acc, i -> acc * i.odds }
        val bet = BetEntity(
            ticket = Random.nextLong(10_000_000_000L, 99_999_999_999L).toString(),
            placedAt = System.currentTimeMillis(),
            type = if (items.size == 1) "Single" else "Accumulator",
            stake = stake,
            totalOdds = total,
            status = "Accepted",
            payout = Math.round(stake * total * 100.0) / 100.0,
            currency = s.currency
        )
        val legs = items.map { i ->
            BetLegEntity(
                betId = 0L, matchId = i.match.id,
                leagueName = if (i.match.country.isBlank() || i.match.country == "World") i.match.league else "${i.match.country}. ${i.match.league}",
                home = i.match.home, away = i.match.away, kickoff = i.match.kickoff,
                market = i.pick.market, selection = i.pick.sel,
                label = pickLabel(i.pick.market, i.pick.sel, i.match.home, i.match.away),
                odds = i.odds,
                homeScore = i.match.homeScore, awayScore = i.match.awayScore,
                htHome = i.match.htHome, htAway = i.match.htAway, minute = i.match.minute,
                isLive = i.match.status == MatchStatus.LIVE
            )
        }
        mutex.withLock { dao.placeBet(bet, legs) }
        slip.value = emptyList()
        settle()
        return null
    }

    // ---------------------------------------------------------------- auto settlement
    private suspend fun settle() {
        mutex.withLock {
            for (bet in dao.activeBets()) {
                var pending = false
                var lost = false
                var live = false
                for (leg in dao.legsOf(bet.id)) {
                    val m = repo.resolve(leg.matchId, leg.kickoff)
                    if (m == null) {                       // result not available yet
                        if (leg.result == "Lost") lost = true else if (leg.result == "Pending") pending = true
                        continue
                    }
                    val finished = m.status == MatchStatus.FINISHED
                    val res = evaluate(leg.market, leg.selection, m.homeScore, m.awayScore, finished)
                    val result = when (res) {
                        true -> "Won"
                        false -> "Lost"
                        null -> "Pending"
                    }
                    val isLive = m.status == MatchStatus.LIVE
                    val upd = leg.copy(
                        homeScore = m.homeScore, awayScore = m.awayScore,
                        htHome = m.htHome, htAway = m.htAway, minute = m.minute,
                        isLive = isLive, result = result
                    )
                    if (upd != leg) dao.updateLeg(upd)
                    if (result == "Lost") lost = true
                    if (result == "Pending") pending = true
                    if (isLive) live = true
                }
                when {
                    lost -> dao.updateBet(bet.copy(status = "Lost"))
                    !pending -> {
                        dao.updateBet(bet.copy(status = "Paid out"))
                        dao.addBalance(bet.payout)         // winnings credited to the wallet
                    }
                    else -> {
                        val st = if (live) "Live" else "Accepted"
                        if (st != bet.status) dao.updateBet(bet.copy(status = st))
                    }
                }
            }
        }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/MatchDetailsScreen.kt`

```kotlin
package com.pitchpulse.app.ui

import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.pitchpulse.app.data.Match
import com.pitchpulse.app.data.MatchStatus
import com.pitchpulse.app.data.Pick
import com.pitchpulse.app.ui.theme.LocalPalette

@Composable
fun MatchDetailsScreen(vm: MainViewModel, id: Int, onBack: () -> Unit) {
    val p = LocalPalette.current
    val matches by vm.matches.collectAsState()
    val slip by vm.slip.collectAsState()
    val m = matches.find { it.id == id }
    if (m == null) {
        Column(Modifier.fillMaxSize().background(p.bg)) { DetailsTopBar("", onBack) }
        return
    }
    val picked = slip.find { it.matchId == m.id }
    val open = m.status != MatchStatus.FINISHED

    Column(Modifier.fillMaxSize().background(p.bg)) {
        DetailsTopBar(m.league, onBack)
        LazyColumn(
            contentPadding = PaddingValues(12.dp, 12.dp, 12.dp, 96.dp),
            verticalArrangement = Arrangement.spacedBy(10.dp)
        ) {
            item { HeaderCard(m) }
            item { MarketCard("Match result (1X2)", listOf("1" to "1", "X" to "X", "2" to "2"), "1X2", m, picked, open) { mk, s -> vm.togglePick(m, mk, s) } }
            item { MarketCard("Total goals", listOf("Over" to "Over 2.5", "Under" to "Under 2.5"), "OU", m, picked, open) { mk, s -> vm.togglePick(m, mk, s) } }
            item { MarketCard("Both teams to score", listOf("Yes" to "Yes", "No" to "No"), "BTTS", m, picked, open) { mk, s -> vm.togglePick(m, mk, s) } }
            item { MarketCard("Double chance", listOf("1X" to "1X", "12" to "12", "X2" to "X2"), "DC", m, picked, open) { mk, s -> vm.togglePick(m, mk, s) } }
        }
    }
}

@Composable
private fun HeaderCard(m: Match) {
    val p = LocalPalette.current
    val shape = RoundedCornerShape(12.dp)
    Column(
        Modifier.fillMaxWidth().clip(shape).background(p.card).border(1.dp, p.border, shape).padding(14.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("⚽  Football. ${m.league}", color = p.sub, fontSize = 12.sp)
            if (m.status == MatchStatus.LIVE) {
                Spacer(Modifier.width(8.dp)); LiveBadge()
            }
        }
        Spacer(Modifier.height(14.dp))
        ScoreRow(
            m.home, m.away,
            if (m.status == MatchStatus.UPCOMING) "vs" else "${m.homeScore} : ${m.awayScore}",
            crest = 48.dp, scoreSize = 30.sp, homeUrl = m.homeCrest, awayUrl = m.awayCrest
        )
        Spacer(Modifier.height(10.dp))
        val info = when (m.status) {
            MatchStatus.UPCOMING -> "${dayLabel(m.kickoff)}, ${fmtTime(m.kickoff)}"
            MatchStatus.LIVE -> if (m.period == "HT") "Half time" else "${m.minute}'"
            MatchStatus.FINISHED -> "Full time"
        }
        Text(info, color = if (m.status == MatchStatus.LIVE) p.live else p.sub, fontWeight = FontWeight.SemiBold, fontSize = 13.sp)
        if (m.status != MatchStatus.UPCOMING && m.minute >= 45) {
            Text("1st half: ${m.htHome}:${m.htAway}", color = p.sub, fontSize = 12.sp)
        }
    }
}

@Composable
private fun MarketCard(
    title: String, options: List<Pair<String, String>>, market: String, m: Match,
    picked: Pick?, enabled: Boolean, onPick: (String, String) -> Unit
) {
    // markets the bookmakers don't price for this match are simply not shown
    if (options.none { m.odds["$market:${it.first}"] != null }) return
    val p = LocalPalette.current
    val shape = RoundedCornerShape(12.dp)
    Column(Modifier.fillMaxWidth().clip(shape).background(p.card).border(1.dp, p.border, shape).padding(12.dp)) {
        Text(title, fontWeight = FontWeight.SemiBold, fontSize = 14.sp, textAlign = TextAlign.Start)
        Spacer(Modifier.height(10.dp))
        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(6.dp)) {
            options.forEach { (sel, label) ->
                OddsPill(label, m.odds["$market:$sel"], picked?.market == market && picked.sel == sel, enabled, Modifier.weight(1f)) {
                    onPick(market, sel)
                }
            }
        }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/SportsbookScreen.kt`

```kotlin
package com.pitchpulse.app.ui

import androidx.compose.foundation.*
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.pitchpulse.app.data.Match
import com.pitchpulse.app.data.MatchStatus
import com.pitchpulse.app.data.Pick
import com.pitchpulse.app.ui.theme.LocalPalette

private val MAIN = setOf("EPL", "La Liga", "Serie A", "Bundesliga", "UCL")
private val CHIPS = listOf("All", "EPL", "La Liga", "Serie A", "Bundesliga", "UCL", "World Cup", "National", "Other")

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SportsbookScreen(
    vm: MainViewModel, balance: String, dark: Boolean,
    onWallet: () -> Unit, onTheme: () -> Unit, onOpenMatch: (Int) -> Unit
) {
    val p = LocalPalette.current
    val matches by vm.matches.collectAsState()
    val slip by vm.slip.collectAsState()
    val filter by vm.filter.collectAsState()
    val refreshing by vm.refreshing.collectAsState()
    var tab by rememberSaveable { mutableStateOf(0) }

    val lists = remember(matches, filter) {
        val f = matches.filter {
            when (filter) {
                "All" -> true
                "National" -> it.national
                "Other" -> !it.national && it.leagueKey !in MAIN
                else -> it.leagueKey == filter
            }
        }
        listOf(
            f.filter { it.status == MatchStatus.LIVE }.sortedBy { it.kickoff },
            f.filter { it.status == MatchStatus.UPCOMING }.sortedBy { it.kickoff },
            f.filter { it.status == MatchStatus.FINISHED }.sortedByDescending { it.kickoff }
        )
    }
    val shown = lists[tab]

    Column(Modifier.fillMaxSize().background(p.bg)) {
        AppTopBar(balance, dark, onWallet, onTheme)
        LazyRow(
            contentPadding = PaddingValues(horizontal = 12.dp, vertical = 10.dp),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(CHIPS) { c -> PillChip(c, filter == c) { vm.filter.value = c } }
        }
        Row(Modifier.fillMaxWidth().padding(horizontal = 12.dp), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            listOf("Live" to 0, "Upcoming" to 1, "Results" to 2).forEach { (name, idx) ->
                val sel = tab == idx
                Text(
                    "$name (${lists[idx].size})",
                    color = if (sel) p.primary else p.sub,
                    fontWeight = if (sel) FontWeight.Bold else FontWeight.Medium,
                    fontSize = 14.sp,
                    modifier = Modifier.weight(1f).clip(RoundedCornerShape(10.dp))
                        .background(if (sel) p.chip else p.bg)
                        .clickable { tab = idx }.padding(vertical = 10.dp),
                    textAlign = androidx.compose.ui.text.style.TextAlign.Center
                )
            }
        }
        PullToRefreshBox(
            isRefreshing = refreshing,
            onRefresh = { vm.pullRefresh() },
            modifier = Modifier.fillMaxSize()
        ) {
            LazyColumn(
                Modifier.fillMaxSize(),
                contentPadding = PaddingValues(12.dp, 10.dp, 12.dp, 96.dp),
                verticalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                if (shown.isEmpty()) {
                    item {
                        Box(Modifier.fillParentMaxWidth().padding(top = 80.dp), contentAlignment = Alignment.TopCenter) {
                            Text("No matches here right now", color = p.sub)
                        }
                    }
                }
                var lastDay = ""
                shown.forEach { m ->
                    val d = dayLabel(m.kickoff)
                    if (tab != 0 && d != lastDay) {
                        lastDay = d
                        item(key = "h$d") {
                            Text(d, color = p.sub, fontWeight = FontWeight.SemiBold, fontSize = 13.sp, modifier = Modifier.padding(top = 6.dp))
                        }
                    }
                    item(key = m.id) {
                        MatchCard(
                            m = m, picked = slip.find { it.matchId == m.id },
                            onOpen = { onOpenMatch(m.id) },
                            onPick = { market, sel -> vm.togglePick(m, market, sel) }
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun MatchCard(m: Match, picked: Pick?, onOpen: () -> Unit, onPick: (String, String) -> Unit) {
    val p = LocalPalette.current
    val shape = RoundedCornerShape(12.dp)
    val open = m.status != MatchStatus.FINISHED
    Column(
        Modifier.fillMaxWidth().clip(shape).background(p.card).border(1.dp, p.border, shape)
            .clickable(onClick = onOpen).padding(12.dp)
    ) {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("⚽  ${m.league}", color = p.sub, fontSize = 12.sp, modifier = Modifier.weight(1f))
            when (m.status) {
                MatchStatus.LIVE -> {
                    LiveBadge()
                    Spacer(Modifier.width(6.dp))
                    Text(
                        if (m.period == "HT") "HT" else "${m.minute}'",
                        color = p.live, fontWeight = FontWeight.Bold, fontSize = 13.sp
                    )
                }
                MatchStatus.UPCOMING -> Text(fmtTime(m.kickoff), fontWeight = FontWeight.SemiBold, fontSize = 13.sp)
                MatchStatus.FINISHED -> Text("FT", color = p.sub, fontWeight = FontWeight.SemiBold, fontSize = 12.sp)
            }
        }
        Spacer(Modifier.height(12.dp))
        ScoreRow(
            m.home, m.away,
            if (m.status == MatchStatus.UPCOMING) "vs" else "${m.homeScore} : ${m.awayScore}",
            homeUrl = m.homeCrest, awayUrl = m.awayCrest
        )
        Spacer(Modifier.height(12.dp))
        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(6.dp)) {
            listOf("1", "X", "2").forEach { s ->
                OddsPill(s, m.odds["1X2:$s"], picked?.market == "1X2" && picked.sel == s, open, Modifier.weight(1f)) {
                    onPick("1X2", s)
                }
            }
        }
        Spacer(Modifier.height(6.dp))
        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(6.dp)) {
            listOf("Over" to "Over 2.5", "Under" to "Under 2.5").forEach { (s, label) ->
                OddsPill(label, m.odds["OU:$s"], picked?.market == "OU" && picked.sel == s, open, Modifier.weight(1f)) {
                    onPick("OU", s)
                }
            }
        }
    }
}

```

## `app/src/main/java/com/pitchpulse/app/ui/theme/Color.kt`

```kotlin
package com.pitchpulse.app.ui.theme

import androidx.compose.runtime.staticCompositionLocalOf
import androidx.compose.ui.graphics.Color

data class Palette(
    val bg: Color,
    val card: Color,
    val ink: Color,
    val sub: Color,
    val border: Color,
    val primary: Color,
    val onPrimary: Color,
    val win: Color,
    val live: Color,
    val chip: Color,
    val amber: Color
)

val LightPalette = Palette(
    bg = Color(0xFFF4F6FB), card = Color(0xFFFFFFFF), ink = Color(0xFF111827),
    sub = Color(0xFF6B7280), border = Color(0xFFE5E7EB), primary = Color(0xFF4F46E5),
    onPrimary = Color.White, win = Color(0xFF0E9F6E), live = Color(0xFFE11D48),
    chip = Color(0xFFF1F3F9), amber = Color(0xFFF59E0B)
)

val DarkPalette = Palette(
    bg = Color(0xFF0E1320), card = Color(0xFF182032), ink = Color(0xFFF3F4F6),
    sub = Color(0xFF9CA3AF), border = Color(0xFF2A3347), primary = Color(0xFF818CF8),
    onPrimary = Color(0xFF0E1320), win = Color(0xFF34D399), live = Color(0xFFFB7185),
    chip = Color(0xFF222B40), amber = Color(0xFFFBBF24)
)

val LocalPalette = staticCompositionLocalOf { LightPalette }

```

## `app/src/main/java/com/pitchpulse/app/ui/theme/Theme.kt`

```kotlin
package com.pitchpulse.app.ui.theme

import android.app.Activity
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.SideEffect
import androidx.compose.ui.graphics.toArgb
import androidx.compose.ui.platform.LocalView
import androidx.core.view.WindowCompat

@Composable
fun PitchTheme(dark: Boolean, content: @Composable () -> Unit) {
    val p = if (dark) DarkPalette else LightPalette
    val scheme = if (dark) {
        darkColorScheme(
            primary = p.primary, onPrimary = p.onPrimary, background = p.bg, surface = p.card,
            onBackground = p.ink, onSurface = p.ink, surfaceVariant = p.chip, outline = p.border
        )
    } else {
        lightColorScheme(
            primary = p.primary, onPrimary = p.onPrimary, background = p.bg, surface = p.card,
            onBackground = p.ink, onSurface = p.ink, surfaceVariant = p.chip, outline = p.border
        )
    }
    val view = LocalView.current
    if (!view.isInEditMode) {
        SideEffect {
            val window = (view.context as Activity).window
            window.statusBarColor = p.card.toArgb()
            WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars = !dark
        }
    }
    CompositionLocalProvider(LocalPalette provides p) {
        MaterialTheme(colorScheme = scheme) {
            Surface(color = p.bg, contentColor = p.ink, content = content)
        }
    }
}

```

## `app/src/main/res/drawable/ic_launcher_foreground.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp"
    android:height="108dp"
    android:viewportWidth="108"
    android:viewportHeight="108">
    <path
        android:fillColor="#FFFFFF"
        android:pathData="M32,54a22,22 0,1 1,44 0a22,22 0,1 1,-44 0z" />
    <path
        android:fillColor="#00000000"
        android:strokeColor="#4F46E5"
        android:strokeWidth="4"
        android:strokeLineCap="round"
        android:strokeLineJoin="round"
        android:pathData="M37,56 L46,56 L50,45 L57,67 L62,52 L71,52" />
</vector>

```

## `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_launcher_background" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>

```

## `app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_launcher_background" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>

```

## `app/src/main/res/values/ic_launcher_background.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="ic_launcher_background">#4F46E5</color>
</resources>

```

## `app/src/main/res/values/strings.xml`

```xml
<resources>
    <string name="app_name">PitchPulse</string>
</resources>

```

## `app/src/main/res/values/themes.xml`

```xml
<resources>
    <style name="Theme.PitchPulse" parent="android:Theme.Material.Light.NoActionBar">
        <item name="android:statusBarColor">@android:color/white</item>
        <item name="android:windowLightStatusBar">true</item>
    </style>
</resources>

```

## `build.gradle.kts`

```kotlin
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
    id("com.google.devtools.ksp") version "1.9.24-1.0.20" apply false
}

```

## `gradle.properties`

```
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
android.suppressUnsupportedCompileSdk=35

```

## `settings.gradle.kts`

```kotlin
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
rootProject.name = "PitchPulse"
include(":app")

```

