Here is every file. Copy each one exactly as shown:

---

### `pubspec.yaml`
```yaml
name: typecraft
description: TypeCraft – Type faster, spell smarter.
publish_to: none
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  google_fonts: ^6.2.1
  shared_preferences: ^2.2.3

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0

flutter:
  uses-material-design: true
```

---

### `lib/main.dart`
```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'theme/app_theme.dart';
import 'screens/home_screen.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  SystemChrome.setPreferredOrientations([
    DeviceOrientation.portraitUp,
    DeviceOrientation.portraitDown,
  ]);
  SystemChrome.setSystemUIOverlayStyle(const SystemUiOverlayStyle(
    statusBarColor: Colors.transparent,
    statusBarIconBrightness: Brightness.light,
    statusBarBrightness: Brightness.dark,
  ));
  runApp(const TypeCraftApp());
}

class TypeCraftApp extends StatelessWidget {
  const TypeCraftApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'TypeCraft',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.dark,
      home: const HomeScreen(),
    );
  }
}
```

---

### `lib/theme/app_theme.dart`
```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

class AppColors {
  static const bg         = Color(0xFF08080F);
  static const surface    = Color(0xFF101018);
  static const card       = Color(0xFF161622);
  static const card2      = Color(0xFF1C1C2A);
  static const border     = Color(0xFF222234);
  static const border2    = Color(0xFF2A2A3E);
  static const accent     = Color(0xFF7B6EF6);
  static const accentDim  = Color(0x207B6EF6);
  static const accentGlow = Color(0x407B6EF6);
  static const green      = Color(0xFF2DD97A);
  static const greenDim   = Color(0x1F2DD97A);
  static const red        = Color(0xFFFF5470);
  static const yellow     = Color(0xFFF5A623);
  static const blue       = Color(0xFF38BDF8);
  static const textPrimary = Color(0xFFEEEEFF);
  static const textSub     = Color(0xFF7878A0);
  static const textMuted   = Color(0xFF383854);
}

class AppTheme {
  static ThemeData get dark => ThemeData(
    brightness: Brightness.dark,
    scaffoldBackgroundColor: AppColors.bg,
    colorScheme: const ColorScheme.dark(
      primary: AppColors.accent,
      surface: AppColors.surface,
    ),
    textTheme: GoogleFonts.interTextTheme(ThemeData.dark().textTheme),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: AppColors.surface,
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(10),
        borderSide: const BorderSide(color: AppColors.border2),
      ),
      enabledBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(10),
        borderSide: const BorderSide(color: AppColors.border2),
      ),
      focusedBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(10),
        borderSide: const BorderSide(color: AppColors.accent, width: 1.5),
      ),
      hintStyle: GoogleFonts.spaceMono(color: AppColors.textMuted, fontSize: 13),
      contentPadding: const EdgeInsets.symmetric(horizontal: 14, vertical: 12),
    ),
    useMaterial3: true,
  );

  static TextStyle get monoStyle => GoogleFonts.spaceMono(
    color: AppColors.textPrimary, fontSize: 18,
  );

  static TextStyle get labelStyle => GoogleFonts.inter(
    color: AppColors.textSub, fontSize: 10,
    fontWeight: FontWeight.w700, letterSpacing: 0.08,
  );
}
```

---

### `lib/models/word_bank.dart`
```dart
class WordBank {
  static const List<List<String>> typingLevels = [
    // Beginner
    ['cat','dog','run','big','sun','hat','cup','top','fan','map',
     'sit','hot','pen','box','red','leg','arm','ear','eye','lip',
     'bed','egg','ant','bee','fly','web','sky','mud','ice','air',
     'owl','fox','hen','tin','oak','dew','ram','dam','yam','elf'],
    // Elementary
    ['apple','table','house','water','green','happy','light','money',
     'phone','music','world','color','plant','cloud','paper','river',
     'bread','sleep','young','dream','smile','voice','chair','floor',
     'night','heart','brain','found','small','clean','story','black',
     'white','place','every','right','check','front','three','about'],
    // Intermediate
    ['achieve','balance','capable','curious','develop','elegant','freedom',
     'grateful','harmony','involve','journey','kindness','laughter','motivate',
     'natural','outcome','patient','quality','respect','sincere','thoughtful',
     'unique','valuable','wisdom','excellent','flexible','creative','problem',
     'success','practice','climate','culture','digital','ethical','mindful',
     'pattern','process','reflect','support','analyze'],
    // Advanced
    ['accommodate','bureaucracy','conscience','deteriorate','exaggerate',
     'fascinating','fundamental','hypothesis','independent','legislation',
     'mathematical','nevertheless','opportunity','particularly','questionnaire',
     'renaissance','sophisticated','approximately','collaboration','conscientious',
     'extraordinary','magnificent','perpendicular','sustainability','philosophical',
     'unprecedented','perseverance','miscellaneous','simultaneous','unambiguous'],
  ];

  static const List<List<String>> spellingLevels = [
    ['cat','dog','run','hat','cup','big','fan','map','pen','box',
     'ant','bee','sun','sky','mud','fly','egg','arm','eye','ear'],
    ['apple','happy','light','music','world','green','plant','cloud',
     'paper','river','smile','voice','chair','floor','heart','bread',
     'sleep','dream','young','clean'],
    ['achieve','balance','curious','elegant','freedom','grateful','harmony',
     'journey','kindness','sincere','thought','quality','patient','natural',
     'involve','climate','culture','mindful','reflect','process'],
    ['accommodate','conscience','exaggerate','bureaucracy','deteriorate',
     'particularly','sophisticated','questionnaire','nevertheless','extraordinary',
     'perseverance','collaboration','philosophical','unprecedented','conscientious'],
  ];

  static const List<String> levelNames = ['Beginner','Elementary','Intermediate','Advanced'];
}
```

---

### `lib/widgets/level_card.dart`
```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import '../theme/app_theme.dart';

class LevelCard extends StatelessWidget {
  final int index;
  final String label;
  final bool selected;
  final VoidCallback onTap;

  const LevelCard({
    super.key,
    required this.index,
    required this.label,
    required this.selected,
    required this.onTap,
  });

  static const List<IconData> _icons = [
    Icons.eco_rounded,
    Icons.menu_book_rounded,
    Icons.school_rounded,
    Icons.local_fire_department_rounded,
  ];

  static const List<Color> _iconColors = [
    Color(0xFF2DD97A),
    Color(0xFF38BDF8),
    Color(0xFFA78BFA),
    Color(0xFFF5A623),
  ];

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 180),
        padding: const EdgeInsets.symmetric(vertical: 10, horizontal: 6),
        decoration: BoxDecoration(
          color: selected ? AppColors.accentDim : AppColors.card,
          borderRadius: BorderRadius.circular(12),
          border: Border.all(
            color: selected ? AppColors.accent : AppColors.border,
            width: selected ? 1.5 : 1.0,
          ),
        ),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(
              _icons[index],
              color: selected ? _iconColors[index] : _iconColors[index].withOpacity(0.5),
              size: 20,
            ),
            const SizedBox(height: 5),
            Text(
              label,
              style: GoogleFonts.inter(
                color: selected ? AppColors.textPrimary : AppColors.textSub,
                fontSize: 11,
                fontWeight: FontWeight.w700,
                letterSpacing: -0.1,
              ),
              textAlign: TextAlign.center,
              maxLines: 1,
              overflow: TextOverflow.ellipsis,
            ),
          ],
        ),
      ),
    );
  }
}
```

---

### `lib/widgets/stat_chip.dart`
```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import '../theme/app_theme.dart';

class StatChip extends StatelessWidget {
  final String value;
  final String label;
  final Color color;

  const StatChip({
    super.key,
    required this.value,
    required this.label,
    required this.color,
  });

  @override
  Widget build(BuildContext context) {
    return Expanded(
      child: Container(
        padding: const EdgeInsets.symmetric(vertical: 9, horizontal: 4),
        decoration: BoxDecoration(
          color: AppColors.card,
          borderRadius: BorderRadius.circular(10),
          border: Border.all(color: AppColors.border, width: 1),
        ),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(
              value,
              style: GoogleFonts.spaceMono(
                color: color, fontSize: 18,
                fontWeight: FontWeight.w700, height: 1,
              ),
            ),
            const SizedBox(height: 3),
            Text(
              label,
              style: GoogleFonts.inter(
                color: AppColors.textSub, fontSize: 8,
                fontWeight: FontWeight.w700, letterSpacing: 0.07,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

### `lib/widgets/result_card.dart`
```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import '../theme/app_theme.dart';

class ResultCard extends StatelessWidget {
  final int wpm;
  final int accuracy;
  final int bestStreak;
  final int mistakes;
  final List<String> missedWords;
  final VoidCallback onRetry;

  const ResultCard({
    super.key,
    required this.wpm,
    required this.accuracy,
    required this.bestStreak,
    required this.mistakes,
    required this.missedWords,
    required this.onRetry,
  });

  String get _emoji {
    if (wpm > 80) return '🔥';
    if (wpm > 50) return '🚀';
    if (wpm > 30) return '⭐';
    return '💪';
  }

  String get _message {
    if (wpm > 80) return 'Blazing Fast!';
    if (wpm > 50) return 'Great Speed!';
    if (wpm > 30) return 'Good Job!';
    return 'Keep Practicing!';
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(24),
      decoration: BoxDecoration(
        color: AppColors.card,
        borderRadius: BorderRadius.circular(22),
        border: Border.all(color: AppColors.accent, width: 1.5),
      ),
      child: Column(
        children: [
          Text(_emoji, style: const TextStyle(fontSize: 36)),
          const SizedBox(height: 6),
          Text(_message, style: GoogleFonts.inter(
            color: AppColors.textPrimary, fontSize: 19, fontWeight: FontWeight.w800)),
          const SizedBox(height: 10),
          Text('$wpm', style: GoogleFonts.spaceMono(
            color: AppColors.accent, fontSize: 56,
            fontWeight: FontWeight.w700, height: 1)),
          Text('words per minute', style: GoogleFonts.inter(
            color: AppColors.textSub, fontSize: 11)),
          const SizedBox(height: 14),
          Row(children: [
            _statBox('$accuracy%', 'ACCURACY', AppColors.green),
            const SizedBox(width: 7),
            _statBox('$bestStreak', 'BEST STREAK', AppColors.yellow),
            const SizedBox(width: 7),
            _statBox('$mistakes', 'MISTAKES', AppColors.red),
          ]),
          if (missedWords.isNotEmpty) ...[
            const SizedBox(height: 14),
            Align(
              alignment: Alignment.centerLeft,
              child: Text('REVIEW', style: GoogleFonts.inter(
                color: AppColors.textSub, fontSize: 9,
                fontWeight: FontWeight.w700, letterSpacing: 0.07)),
            ),
            const SizedBox(height: 6),
            Wrap(
              spacing: 5, runSpacing: 5,
              children: missedWords.take(8).map((w) => Container(
                padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 3),
                decoration: BoxDecoration(
                  color: AppColors.red.withOpacity(0.1),
                  borderRadius: BorderRadius.circular(5),
                  border: Border.all(color: AppColors.red, width: 1),
                ),
                child: Text(w, style: GoogleFonts.spaceMono(
                  color: AppColors.red, fontSize: 11)),
              )).toList(),
            ),
          ],
          const SizedBox(height: 18),
          SizedBox(
            width: double.infinity,
            child: ElevatedButton(
              onPressed: onRetry,
              style: ElevatedButton.styleFrom(
                backgroundColor: AppColors.accent,
                foregroundColor: Colors.white,
                padding: const EdgeInsets.symmetric(vertical: 15),
                shape: const StadiumBorder(), elevation: 0,
              ),
              child: Text('Try Again', style: GoogleFonts.inter(
                fontSize: 15, fontWeight: FontWeight.w700)),
            ),
          ),
        ],
      ),
    );
  }

  Widget _statBox(String value, String label, Color color) {
    return Expanded(
      child: Container(
        padding: const EdgeInsets.symmetric(vertical: 10, horizontal: 6),
        decoration: BoxDecoration(
          color: AppColors.surface, borderRadius: BorderRadius.circular(9)),
        child: Column(children: [
          Text(value, style: GoogleFonts.spaceMono(
            color: color, fontSize: 18, fontWeight: FontWeight.w700)),
          const SizedBox(height: 2),
          Text(label, style: GoogleFonts.inter(
            color: AppColors.textSub, fontSize: 9, letterSpacing: 0.04),
            textAlign: TextAlign.center),
        ]),
      ),
    );
  }
}
```

---

### `lib/screens/home_screen.dart`
```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import '../theme/app_theme.dart';
import 'typing_screen.dart';
import 'spelling_screen.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});
  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _tabIndex = 0;
  static const _screens = [TypingScreen(), SpellingScreen()];

  @override
  Widget build(BuildContext context) {
    return PopScope(
      canPop: false,
      onPopInvokedWithResult: (didPop, _) async {
        if (didPop) return;
        final shouldExit = await showDialog<bool>(
          context: context,
          builder: (ctx) => AlertDialog(
            backgroundColor: AppColors.card,
            shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(18)),
            title: Text('Quit TypeCraft?', style: GoogleFonts.inter(
              color: AppColors.textPrimary, fontWeight: FontWeight.w700)),
            content: Text('Your progress will be lost.',
              style: GoogleFonts.inter(color: AppColors.textSub)),
            actions: [
              TextButton(
                onPressed: () => Navigator.pop(ctx, false),
                child: Text('Cancel', style: GoogleFonts.inter(color: AppColors.textSub))),
              TextButton(
                onPressed: () => Navigator.pop(ctx, true),
                child: Text('Quit', style: GoogleFonts.inter(
                  color: AppColors.red, fontWeight: FontWeight.w700))),
            ],
          ),
        );
        if (shouldExit == true && context.mounted) Navigator.of(context).pop();
      },
      child: Scaffold(
        backgroundColor: AppColors.bg,
        appBar: AppBar(
          backgroundColor: AppColors.bg,
          elevation: 0,
          scrolledUnderElevation: 0,
          centerTitle: false,
          title: Row(children: [
            Container(
              width: 34, height: 34,
              decoration: BoxDecoration(
                gradient: const LinearGradient(
                  colors: [Color(0xFF7B6EF6), Color(0xFF2DD97A)],
                  begin: Alignment.topLeft, end: Alignment.bottomRight),
                borderRadius: BorderRadius.circular(10)),
              child: const Icon(Icons.keyboard_rounded, color: Colors.white, size: 18),
            ),
            const SizedBox(width: 10),
            Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
              ShaderMask(
                shaderCallback: (bounds) => const LinearGradient(
                  colors: [Color(0xFF7B6EF6), Color(0xFFA78BFA), Color(0xFF2DD97A)],
                ).createShader(bounds),
                child: Text('TypeCraft', style: GoogleFonts.inter(
                  color: Colors.white, fontSize: 20,
                  fontWeight: FontWeight.w800, letterSpacing: -0.4)),
              ),
              Text('TYPE FASTER · SPELL SMARTER', style: GoogleFonts.inter(
                color: AppColors.textSub, fontSize: 9,
                fontWeight: FontWeight.w700, letterSpacing: 0.08)),
            ]),
          ]),
        ),
        body: IndexedStack(index: _tabIndex, children: _screens),
        bottomNavigationBar: Container(
          decoration: BoxDecoration(
            color: AppColors.card,
            border: const Border(top: BorderSide(color: AppColors.border, width: 1))),
          child: SafeArea(
            top: false,
            child: Padding(
              padding: const EdgeInsets.symmetric(vertical: 6),
              child: Row(children: [
                _navItem(0, Icons.keyboard_rounded, 'Speed Typing'),
                _navItem(1, Icons.spellcheck_rounded, 'Spelling Quiz'),
              ]),
            ),
          ),
        ),
      ),
    );
  }

  Widget _navItem(int index, IconData icon, String label) {
    final active = _tabIndex == index;
    return Expanded(
      child: GestureDetector(
        behavior: HitTestBehavior.opaque,
        onTap: () => setState(() => _tabIndex = index),
        child: Column(mainAxisSize: MainAxisSize.min, children: [
          AnimatedContainer(
            duration: const Duration(milliseconds: 180),
            padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 6),
            decoration: BoxDecoration(
              color: active ? AppColors.accentDim : Colors.transparent,
              borderRadius: BorderRadius.circular(50)),
            child: Icon(icon,
              color: active ? AppColors.accent : AppColors.textSub, size: 22)),
          const SizedBox(height: 2),
          Text(label, style: GoogleFonts.inter(
            color: active ? AppColors.accent : AppColors.textSub,
            fontSize: 11,
            fontWeight: active ? FontWeight.w700 : FontWeight.w500)),
        ]),
      ),
    );
  }
}
```

---

### `lib/screens/typing_screen.dart`
```dart
import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:shared_preferences/shared_preferences.dart';
import '../theme/app_theme.dart';
import '../models/word_bank.dart';
import '../widgets/level_card.dart';
import '../widgets/stat_chip.dart';
import '../widgets/result_card.dart';

enum TypingMode { defaultLevel, custom }
enum GameState { idle, playing, finished }

class TypingScreen extends StatefulWidget {
  const TypingScreen({super.key});
  @override
  State<TypingScreen> createState() => _TypingScreenState();
}

class _TypingScreenState extends State<TypingScreen> {
  TypingMode _wordMode = TypingMode.defaultLevel;
  int _level = 0;
  int _timerDuration = 30;
  GameState _gameState = GameState.idle;
  List<String> _words = [];
  int _curIdx = 0;
  String _curTyped = '';
  int _timerLeft = 30;
  DateTime? _startTime;
  int _correct = 0;
  int _wrong = 0;
  int _streak = 0;
  int _bestStreak = 0;
  List<String> _missed = [];
  int _bestWpm = 0;

  final TextEditingController _inputController = TextEditingController();
  final FocusNode _focusNode = FocusNode();
  final ScrollController _scrollController = ScrollController();
  final TextEditingController _customController = TextEditingController();
  Timer? _timer;
  final List<GlobalKey> _wordKeys = [];

  @override
  void initState() {
    super.initState();
    _loadBestWpm();
  }

  @override
  void dispose() {
    _timer?.cancel();
    _inputController.dispose();
    _focusNode.dispose();
    _scrollController.dispose();
    _customController.dispose();
    super.dispose();
  }

  Future<void> _loadBestWpm() async {
    final prefs = await SharedPreferences.getInstance();
    if (mounted) setState(() => _bestWpm = prefs.getInt('best_wpm') ?? 0);
  }

  Future<void> _saveBestWpm(int wpm) async {
    if (wpm > _bestWpm) {
      _bestWpm = wpm;
      final prefs = await SharedPreferences.getInstance();
      await prefs.setInt('best_wpm', wpm);
    }
  }

  List<String> _getWordPool() {
    if (_wordMode == TypingMode.custom) {
      final words = _customController.text
          .split(RegExp(r'[\s,]+'))
          .map((w) => w.trim().toLowerCase())
          .where((w) => w.isNotEmpty)
          .toList();
      return words.length >= 2 ? words : WordBank.typingLevels[_level];
    }
    return WordBank.typingLevels[_level];
  }

  void _startGame() {
    _timer?.cancel();
    final pool = [..._getWordPool()]..shuffle(Random());
    final words = <String>[];
    while (words.length < 60) words.addAll(pool);
    setState(() {
      _words = words.take(60).toList();
      _wordKeys.clear();
      for (var _ in _words) _wordKeys.add(GlobalKey());
      _curIdx = 0; _curTyped = '';
      _correct = 0; _wrong = 0; _streak = 0; _bestStreak = 0;
      _missed = []; _timerLeft = _timerDuration;
      _startTime = null; _gameState = GameState.playing;
    });
    _inputController.clear();
    WidgetsBinding.instance.addPostFrameCallback((_) => _focusNode.requestFocus());
  }

  void _resetGame() {
    _timer?.cancel();
    setState(() {
      _gameState = GameState.idle; _curIdx = 0; _curTyped = '';
      _correct = 0; _wrong = 0; _streak = 0;
      _timerLeft = _timerDuration; _startTime = null;
      _missed = []; _words = []; _wordKeys.clear();
    });
    _inputController.clear();
  }

  void _startTimer() {
    _startTime = DateTime.now();
    _timer = Timer.periodic(const Duration(seconds: 1), (t) {
      if (!mounted) { t.cancel(); return; }
      setState(() => _timerLeft--);
      if (_timerLeft <= 0) { t.cancel(); _endGame(); }
    });
  }

  int get _elapsedSeconds =>
    _startTime == null ? 1 : max(1, DateTime.now().difference(_startTime!).inSeconds);

  int get _wpm => _startTime == null ? 0 : (_correct / (_elapsedSeconds / 60)).round();

  int get _accuracy {
    final total = _correct + _wrong;
    return total == 0 ? 100 : (_correct / total * 100).round();
  }

  void _onInputChanged(String value) {
    if (_gameState != GameState.playing) return;
    if (value.contains(' ')) {
      final typed = value.replaceAll(' ', '').trim();
      _inputController.clear();
      _submitWord(typed);
      return;
    }
    setState(() => _curTyped = value);
  }

  void _submitWord(String typed) {
    if (typed.isEmpty) return;
    if (_startTime == null) _startTimer();
    final word = _words[_curIdx];
    final ok = typed == word;
    if (ok) {
      _correct++; _streak++;
      if (_streak > _bestStreak) _bestStreak = _streak;
    } else {
      _wrong++; _streak = 0; _missed.add(word);
    }
    setState(() { _curTyped = ''; _curIdx++; });
    if (_curIdx >= _words.length) { _endGame(); return; }
    WidgetsBinding.instance.addPostFrameCallback((_) => _scrollToCurrent());
  }

  void _scrollToCurrent() {
    if (_curIdx >= _wordKeys.length) return;
    final ctx = _wordKeys[_curIdx].currentContext;
    if (ctx == null) return;
    final box = ctx.findRenderObject() as RenderBox?;
    if (box == null) return;
    final pos = box.localToGlobal(Offset.zero);
    if (pos.dy > 200) {
      _scrollController.animateTo(
        _scrollController.offset + 47.5,
        duration: const Duration(milliseconds: 180),
        curve: Curves.easeOut,
      );
    }
  }

  void _endGame() {
    _timer?.cancel();
    _saveBestWpm(_wpm);
    if (mounted) setState(() => _gameState = GameState.finished);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.bg,
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              _buildModeTabs(), const SizedBox(height: 14),
              if (_wordMode == TypingMode.defaultLevel) ...[
                _buildSectionLabel('LEVEL'), _buildLevelGrid(),
              ] else _buildCustomInput(),
              _buildTimerRow(), const SizedBox(height: 12),
              _buildStatsRow(), const SizedBox(height: 8),
              _buildProgressBar(), const SizedBox(height: 10),
              if (_gameState == GameState.finished)
                ResultCard(
                  wpm: _wpm, accuracy: _accuracy,
                  bestStreak: _bestStreak, mistakes: _wrong,
                  missedWords: _missed, onRetry: _startGame)
              else
                _buildTypingBox(),
              const SizedBox(height: 8),
              _buildKeyHint(), const SizedBox(height: 12),
              _buildControls(), const SizedBox(height: 24),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildModeTabs() {
    return Container(
      decoration: BoxDecoration(color: AppColors.card,
        borderRadius: BorderRadius.circular(10),
        border: Border.all(color: AppColors.border)),
      padding: const EdgeInsets.all(3),
      child: Row(children: [
        _modeTab('Default Levels', TypingMode.defaultLevel),
        _modeTab('My Words', TypingMode.custom),
      ]),
    );
  }

  Widget _modeTab(String label, TypingMode mode) {
    final active = _wordMode == mode;
    return Expanded(child: GestureDetector(
      onTap: () { setState(() => _wordMode = mode); _resetGame(); },
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 180),
        padding: const EdgeInsets.symmetric(vertical: 10),
        decoration: BoxDecoration(
          color: active ? AppColors.accent : Colors.transparent,
          borderRadius: BorderRadius.circular(8)),
        child: Text(label, textAlign: TextAlign.center,
          style: GoogleFonts.inter(
            color: active ? Colors.white : AppColors.textSub,
            fontSize: 12, fontWeight: FontWeight.w600)),
      ),
    ));
  }

  Widget _buildSectionLabel(String text) => Padding(
    padding: const EdgeInsets.only(bottom: 8),
    child: Text(text, style: AppTheme.labelStyle));

  Widget _buildLevelGrid() => Padding(
    padding: const EdgeInsets.only(bottom: 14),
    child: Row(children: List.generate(4, (i) => Expanded(child: Padding(
      padding: EdgeInsets.only(right: i < 3 ? 7 : 0),
      child: LevelCard(index: i, label: WordBank.levelNames[i],
        selected: _level == i,
        onTap: () { setState(() => _level = i); _resetGame(); }),
    )))));

  Widget _buildCustomInput() => Padding(
    padding: const EdgeInsets.only(bottom: 14),
    child: Container(
      padding: const EdgeInsets.all(12),
      decoration: BoxDecoration(color: AppColors.card,
        borderRadius: BorderRadius.circular(14),
        border: Border.all(color: AppColors.border)),
      child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
        Text('YOUR WORDS — comma or space separated', style: AppTheme.labelStyle),
        const SizedBox(height: 8),
        TextField(controller: _customController, maxLines: 3,
          autocorrect: false, enableSuggestions: false,
          style: GoogleFonts.spaceMono(color: AppColors.textPrimary, fontSize: 14),
          decoration: const InputDecoration(hintText: 'apple, banana, universe...')),
        const SizedBox(height: 6),
        Text('Min 2 words. Press Start when ready.',
          style: GoogleFonts.inter(color: AppColors.textSub, fontSize: 10)),
      ]),
    ));

  Widget _buildTimerRow() {
    final options = [15, 30, 60, 120];
    final labels = ['15s', '30s', '60s', '2 min'];
    return Row(children: [
      Text('TIME', style: AppTheme.labelStyle),
      const SizedBox(width: 10),
      ...List.generate(4, (i) => Expanded(child: Padding(
        padding: EdgeInsets.only(left: i == 0 ? 0 : 5),
        child: GestureDetector(
          onTap: () { setState(() => _timerDuration = options[i]); _resetGame(); },
          child: AnimatedContainer(
            duration: const Duration(milliseconds: 180),
            height: 34, alignment: Alignment.center,
            decoration: BoxDecoration(
              color: _timerDuration == options[i] ? AppColors.accentDim : Colors.transparent,
              borderRadius: BorderRadius.circular(50),
              border: Border.all(
                color: _timerDuration == options[i] ? AppColors.accent : AppColors.border)),
            child: Text(labels[i], style: GoogleFonts.spaceMono(
              color: _timerDuration == options[i] ? AppColors.accent : AppColors.textSub,
              fontSize: 12,
              fontWeight: _timerDuration == options[i] ? FontWeight.w700 : FontWeight.w400)),
          ),
        ),
      ))),
    ]);
  }

  Widget _buildStatsRow() => Row(children: [
    StatChip(value: '$_wpm', label: 'WPM', color: AppColors.accent),
    const SizedBox(width: 6),
    StatChip(value: '$_accuracy%', label: 'ACC', color: AppColors.green),
    const SizedBox(width: 6),
    StatChip(value: '$_streak', label: 'STREAK', color: AppColors.yellow),
    const SizedBox(width: 6),
    StatChip(value: '$_timerLeft', label: 'TIME', color: AppColors.red),
  ]);

  Widget _buildProgressBar() => ClipRRect(
    borderRadius: BorderRadius.circular(2),
    child: LinearProgressIndicator(
      value: _words.isEmpty ? 0.0 : _curIdx / _words.length,
      backgroundColor: AppColors.border,
      valueColor: AlwaysStoppedAnimation<Color>(AppColors.accent),
      minHeight: 2));

  Widget _buildTypingBox() {
    return GestureDetector(
      onTap: () { if (_gameState == GameState.playing) _focusNode.requestFocus(); },
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 200),
        width: double.infinity,
        padding: const EdgeInsets.fromLTRB(16, 18, 16, 14),
        decoration: BoxDecoration(
          color: AppColors.card,
          borderRadius: BorderRadius.circular(22),
          border: Border.all(
            color: _focusNode.hasFocus ? AppColors.accent : AppColors.border,
            width: _focusNode.hasFocus ? 1.5 : 1.0),
          boxShadow: _focusNode.hasFocus
            ? [BoxShadow(color: AppColors.accentGlow, blurRadius: 20)] : []),
        child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
          SizedBox(
            height: 190,
            child: _gameState == GameState.idle
              ? Align(alignment: Alignment.centerLeft,
                  child: Text('Press Start to begin...',
                    style: GoogleFonts.spaceMono(color: AppColors.textSub, fontSize: 16)))
              : SingleChildScrollView(
                  controller: _scrollController,
                  physics: const NeverScrollableScrollPhysics(),
                  child: _buildWordDisplay())),
          const SizedBox(height: 12),
          Focus(
            onFocusChange: (hasFocus) => setState(() {}),
            child: TextField(
              controller: _inputController,
              focusNode: _focusNode,
              enabled: _gameState == GameState.playing,
              autocorrect: false, enableSuggestions: false,
              textInputAction: TextInputAction.none,
              style: GoogleFonts.spaceMono(color: AppColors.textPrimary, fontSize: 16),
              onChanged: _onInputChanged,
              onSubmitted: (_) {},
              decoration: const InputDecoration(
                hintText: '⬆ type the word, then Space', isDense: false)),
          ),
        ]),
      ),
    );
  }

  Widget _buildWordDisplay() {
    if (_words.isEmpty) return const SizedBox();
    return Wrap(spacing: 10, runSpacing: 0,
      children: List.generate(_words.length, _buildWordSpan));
  }

  Widget _buildWordSpan(int wi) {
    final word = _words[wi];
    final isCurrent = wi == _curIdx;
    final isPast = wi < _curIdx;
    return KeyedSubtree(
      key: _wordKeys[wi],
      child: Container(
        padding: isCurrent ? const EdgeInsets.symmetric(horizontal: 2) : EdgeInsets.zero,
        decoration: isCurrent ? BoxDecoration(
          color: AppColors.accentDim, borderRadius: BorderRadius.circular(4)) : null,
        child: Row(mainAxisSize: MainAxisSize.min,
          children: List.generate(word.length,
            (ci) => _buildChar(wi, ci, word[ci], isCurrent, isPast))),
      ),
    );
  }

  Widget _buildChar(int wi, int ci, String char, bool isCurrent, bool isPast) {
    Color color;
    if (isPast || !isCurrent) color = AppColors.textMuted;
    else if (ci < _curTyped.length)
      color = _curTyped[ci] == char ? AppColors.green : AppColors.red;
    else if (ci == _curTyped.length) color = AppColors.textPrimary;
    else color = AppColors.textMuted;

    final isCursorPos = isCurrent && ci == _curTyped.length;
    return Stack(alignment: Alignment.bottomLeft, children: [
      Text(char, style: GoogleFonts.spaceMono(
        color: color, fontSize: 19,
        fontWeight: isCurrent ? FontWeight.w700 : FontWeight.w400,
        decoration: (isCurrent && ci < _curTyped.length && _curTyped[ci] != char)
          ? TextDecoration.underline : TextDecoration.none,
        decorationColor: AppColors.red)),
      if (isCursorPos)
        Positioned(bottom: 2, left: 0, child: _BlinkingCursor()),
    ]);
  }

  Widget _buildKeyHint() => Center(child: RichText(text: TextSpan(
    style: GoogleFonts.inter(color: AppColors.textMuted, fontSize: 10),
    children: [
      WidgetSpan(child: _keyBadge('Space')),
      const TextSpan(text: '  next word   '),
      WidgetSpan(child: _keyBadge('Tab')),
      const TextSpan(text: '  restart'),
    ])));

  Widget _keyBadge(String text) => Container(
    padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 1),
    decoration: BoxDecoration(color: AppColors.border2, borderRadius: BorderRadius.circular(4)),
    child: Text(text, style: GoogleFonts.spaceMono(color: AppColors.textSub, fontSize: 10)));

  Widget _buildControls() => Row(
    mainAxisAlignment: MainAxisAlignment.center,
    children: [
      ElevatedButton.icon(
        onPressed: _startGame,
        icon: const Icon(Icons.play_arrow_rounded, size: 18),
        label: Text('Start', style: GoogleFonts.inter(fontSize: 15, fontWeight: FontWeight.w700)),
        style: ElevatedButton.styleFrom(
          backgroundColor: AppColors.accent, foregroundColor: Colors.white,
          padding: const EdgeInsets.symmetric(horizontal: 28, vertical: 15),
          shape: const StadiumBorder(), elevation: 0, minimumSize: const Size(0, 52))),
      const SizedBox(width: 10),
      OutlinedButton.icon(
        onPressed: _resetGame,
        icon: const Icon(Icons.refresh_rounded, size: 16),
        label: Text('Reset', style: GoogleFonts.inter(fontSize: 15, fontWeight: FontWeight.w700)),
        style: OutlinedButton.styleFrom(
          foregroundColor: AppColors.textSub,
          side: const BorderSide(color: AppColors.border2),
          padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 15),
          shape: const StadiumBorder(), minimumSize: const Size(0, 52))),
    ]);
}

class _BlinkingCursor extends StatefulWidget {
  @override
  State<_BlinkingCursor> createState() => _BlinkingCursorState();
}

class _BlinkingCursorState extends State<_BlinkingCursor>
    with SingleTickerProviderStateMixin {
  late AnimationController _ctrl;

  @override
  void initState() {
    super.initState();
    _ctrl = AnimationController(
      vsync: this, duration: const Duration(milliseconds: 650))..repeat(reverse: true);
  }

  @override
  void dispose() { _ctrl.dispose(); super.dispose(); }

  @override
  Widget build(BuildContext context) => FadeTransition(
    opacity: _ctrl,
    child: Container(width: 2, height: 16,
      decoration: BoxDecoration(color: AppColors.accent, borderRadius: BorderRadius.circular(1))));
}
```

---

### `lib/screens/spelling_screen.dart`
```dart
import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:shared_preferences/shared_preferences.dart';
import '../theme/app_theme.dart';
import '../models/word_bank.dart';
import '../widgets/level_card.dart';
import '../widgets/stat_chip.dart';

enum SpellWordMode { defaultLevel, custom }
enum SpellPhase { idle, show, type, done, finished }

class SpellingScreen extends StatefulWidget {
  const SpellingScreen({super.key});
  @override
  State<SpellingScreen> createState() => _SpellingScreenState();
}

class _SpellingScreenState extends State<SpellingScreen>
    with TickerProviderStateMixin {
  SpellWordMode _wordMode = SpellWordMode.defaultLevel;
  int _level = 0;
  SpellPhase _phase = SpellPhase.idle;
  List<String> _words = [];
  int _idx = 0, _score = 0, _streak = 0, _countdown = 3, _bestScore = 0;
  String _typedValue = '';

  final TextEditingController _inputController = TextEditingController();
  final FocusNode _inputFocus = FocusNode();
  final TextEditingController _customController = TextEditingController();
  Timer? _countdownTimer;

  late AnimationController _wordFadeCtrl;
  late Animation<double> _wordFade;
  late AnimationController _resultCtrl;
  late Animation<double> _resultScale;

  @override
  void initState() {
    super.initState();
    _wordFadeCtrl = AnimationController(
      vsync: this, duration: const Duration(milliseconds: 250), value: 1.0);
    _wordFade = CurvedAnimation(parent: _wordFadeCtrl, curve: Curves.easeOut);
    _resultCtrl = AnimationController(
      vsync: this, duration: const Duration(milliseconds: 380));
    _resultScale = CurvedAnimation(parent: _resultCtrl, curve: Curves.elasticOut);
    _loadBestScore();
  }

  @override
  void dispose() {
    _countdownTimer?.cancel();
    _inputController.dispose(); _inputFocus.dispose();
    _customController.dispose();
    _wordFadeCtrl.dispose(); _resultCtrl.dispose();
    super.dispose();
  }

  Future<void> _loadBestScore() async {
    final prefs = await SharedPreferences.getInstance();
    if (mounted) setState(() => _bestScore = prefs.getInt('best_spell_score') ?? 0);
  }

  Future<void> _saveBestScore(int score) async {
    if (score > _bestScore) {
      _bestScore = score;
      final prefs = await SharedPreferences.getInstance();
      await prefs.setInt('best_spell_score', score);
    }
  }

  List<String> _getPool() {
    if (_wordMode == SpellWordMode.custom) {
      final ws = _customController.text
          .split(RegExp(r'[\s,]+'))
          .map((w) => w.trim().toLowerCase())
          .where((w) => w.isNotEmpty).toList();
      return ws.length >= 2 ? ws : WordBank.spellingLevels[_level];
    }
    return WordBank.spellingLevels[_level];
  }

  void _startGame() {
    final pool = [..._getPool()]..shuffle(Random());
    setState(() {
      _words = pool.take(min(pool.length, 15)).toList();
      _idx = 0; _score = 0; _streak = 0;
    });
    _showWord();
  }

  void _showWord() {
    _countdownTimer?.cancel();
    _wordFadeCtrl.forward(from: 0);
    setState(() { _phase = SpellPhase.show; _countdown = 3; _typedValue = ''; });
    _inputController.clear();
    int t = 3;
    _countdownTimer = Timer.periodic(const Duration(seconds: 1), (timer) {
      if (!mounted) { timer.cancel(); return; }
      t--;
      setState(() => _countdown = t);
      if (t <= 0) { timer.cancel(); _startTyping(); }
    });
  }

  void _startTyping() {
    _wordFadeCtrl.reverse();
    setState(() { _phase = SpellPhase.type; _countdown = 10; });
    int t = 10;
    _countdownTimer = Timer.periodic(const Duration(seconds: 1), (timer) {
      if (!mounted) { timer.cancel(); return; }
      t--;
      setState(() => _countdown = t);
      if (t <= 0) { timer.cancel(); _checkSpell(); }
    });
    Future.delayed(const Duration(milliseconds: 120), () {
      if (mounted) _inputFocus.requestFocus();
    });
  }

  void _checkSpell() {
    if (_phase != SpellPhase.type) return;
    _countdownTimer?.cancel();
    final word = _words[_idx];
    final val = _inputController.text.trim().toLowerCase();
    final ok = val == word;
    if (ok) { _score++; _streak++; } else { _streak = 0; }
    setState(() { _phase = SpellPhase.done; _typedValue = val; });
    _inputController.clear();
    _inputFocus.unfocus();
  }

  void _nextWord() {
    if (_phase == SpellPhase.show) { _startTyping(); return; }
    if (_phase == SpellPhase.type) { _checkSpell(); return; }
    if (_phase == SpellPhase.done) {
      final next = _idx + 1;
      if (next >= _words.length) {
        _saveBestScore(_score);
        setState(() => _phase = SpellPhase.finished);
        _resultCtrl.forward(from: 0);
      } else {
        setState(() => _idx = next);
        _showWord();
      }
    }
  }

  void _restartGame() {
    _countdownTimer?.cancel();
    setState(() => _phase = SpellPhase.idle);
  }

  String get _currentWord =>
    _words.isNotEmpty && _idx < _words.length ? _words[_idx] : '';
  int get _total => _words.length;
  int get _pct => _total == 0 ? 0 : (_score / _total * 100).round();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: AppColors.bg,
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
          child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
            _buildModeTabs(), const SizedBox(height: 14),
            if (_phase == SpellPhase.idle || _phase == SpellPhase.finished) ...[
              if (_wordMode == SpellWordMode.defaultLevel) ...[
                _buildSectionLabel('DIFFICULTY'), _buildLevelGrid(),
              ] else _buildCustomInput(),
            ],
            if (_phase != SpellPhase.idle && _phase != SpellPhase.finished) ...[
              _buildStatsRow(), const SizedBox(height: 8),
              _buildProgressBar(), const SizedBox(height: 12),
              _buildSpellCard(), const SizedBox(height: 14),
              _buildSpellControls(),
            ],
            if (_phase == SpellPhase.finished) _buildSpellResult(),
            if (_phase == SpellPhase.idle) ...[
              const SizedBox(height: 16), _buildStartButton(),
            ],
            const SizedBox(height: 24),
          ]),
        ),
      ),
    );
  }

  Widget _buildModeTabs() => Container(
    decoration: BoxDecoration(color: AppColors.card,
      borderRadius: BorderRadius.circular(10),
      border: Border.all(color: AppColors.border)),
    padding: const EdgeInsets.all(3),
    child: Row(children: [
      _modeTab('Default Levels', SpellWordMode.defaultLevel),
      _modeTab('My Words', SpellWordMode.custom),
    ]));

  Widget _modeTab(String label, SpellWordMode mode) {
    final active = _wordMode == mode;
    return Expanded(child: GestureDetector(
      onTap: () {
        setState(() { _wordMode = mode; _phase = SpellPhase.idle; });
        _countdownTimer?.cancel();
      },
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 180),
        padding: const EdgeInsets.symmetric(vertical: 10),
        decoration: BoxDecoration(
          color: active ? AppColors.accent : Colors.transparent,
          borderRadius: BorderRadius.circular(8)),
        child: Text(label, textAlign: TextAlign.center,
          style: GoogleFonts.inter(
            color: active ? Colors.white : AppColors.textSub,
            fontSize: 12, fontWeight: FontWeight.w600)),
      ),
    ));
  }

  Widget _buildSectionLabel(String text) => Padding(
    padding: const EdgeInsets.only(bottom: 8),
    child: Text(text, style: AppTheme.labelStyle));

  Widget _buildLevelGrid() => Padding(
    padding: const EdgeInsets.only(bottom: 14),
    child: Row(children: List.generate(4, (i) => Expanded(child: Padding(
      padding: EdgeInsets.only(right: i < 3 ? 7 : 0),
      child: LevelCard(index: i, label: WordBank.levelNames[i],
        selected: _level == i, onTap: () => setState(() => _level = i)),
    )))));

  Widget _buildCustomInput() => Padding(
    padding: const EdgeInsets.only(bottom: 14),
    child: Container(
      padding: const EdgeInsets.all(12),
      decoration: BoxDecoration(color: AppColors.card,
        borderRadius: BorderRadius.circular(14),
        border: Border.all(color: AppColors.border)),
      child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
        Text('YOUR WORDS TO PRACTICE SPELLING', style: AppTheme.labelStyle),
        const SizedBox(height: 8),
        TextField(controller: _customController, maxLines: 3,
          autocorrect: false, enableSuggestions: false,
          style: GoogleFonts.spaceMono(color: AppColors.textPrimary, fontSize: 14),
          decoration: const InputDecoration(hintText: 'necessary, beautiful, achieve...')),
        const SizedBox(height: 6),
        Text('Word shows briefly → spell from memory.',
          style: GoogleFonts.inter(color: AppColors.textSub, fontSize: 10)),
      ]),
    ));

  Widget _buildStatsRow() => Row(children: [
    StatChip(value: '$_score', label: 'SCORE', color: AppColors.green),
    const SizedBox(width: 6),
    StatChip(value: '#${_idx + 1}', label: 'WORD', color: AppColors.accent),
    const SizedBox(width: 6),
    StatChip(value: '$_streak', label: 'STREAK', color: AppColors.yellow),
    const SizedBox(width: 6),
    StatChip(
      value: _phase == SpellPhase.done ? '—' : '$_countdown',
      label: 'TIME',
      color: _countdown <= 3 && _phase == SpellPhase.type ? AppColors.red : AppColors.textSub),
  ]);

  Widget _buildProgressBar() => ClipRRect(
    borderRadius: BorderRadius.circular(2),
    child: LinearProgressIndicator(
      value: _total == 0 ? 0 : _idx / _total,
      backgroundColor: AppColors.border,
      valueColor: AlwaysStoppedAnimation<Color>(AppColors.accent),
      minHeight: 2));

  Widget _buildSpellCard() {
    final word = _currentWord;
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.fromLTRB(16, 26, 16, 22),
      decoration: BoxDecoration(color: AppColors.card,
        borderRadius: BorderRadius.circular(22),
        border: Border.all(color: AppColors.border, width: 1.5)),
      child: Column(children: [
        Text(_phase == SpellPhase.show ? 'MEMORIZE THIS WORD' : 'NOW SPELL IT!',
          style: GoogleFonts.inter(color: AppColors.textSub, fontSize: 9,
            fontWeight: FontWeight.w700, letterSpacing: 0.12)),
        const SizedBox(height: 18),
        FadeTransition(
          opacity: _wordFade,
          child: Text(word.toUpperCase(),
            style: GoogleFonts.spaceMono(color: AppColors.accent,
              fontSize: 44, fontWeight: FontWeight.w800,
              letterSpacing: 6, height: 1.1),
            textAlign: TextAlign.center)),
        if (_phase == SpellPhase.show) ...[
          const SizedBox(height: 8),
          Text('${word.length} letters',
            style: GoogleFonts.inter(color: AppColors.textSub, fontSize: 11)),
        ],
        if (_phase == SpellPhase.type || _phase == SpellPhase.done) ...[
          const SizedBox(height: 18),
          _buildBlanks(word),
          const SizedBox(height: 14),
          TextField(
            controller: _inputController, focusNode: _inputFocus,
            enabled: _phase == SpellPhase.type,
            autocorrect: false, enableSuggestions: false,
            textAlign: TextAlign.center,
            style: GoogleFonts.spaceMono(color: AppColors.textPrimary, fontSize: 16),
            onChanged: (val) {
              if (val.contains(' ')) {
                _inputController.text = val.replaceAll(' ', '');
                _inputController.selection = TextSelection.fromPosition(
                  TextPosition(offset: _inputController.text.length));
                _checkSpell(); return;
              }
              setState(() => _typedValue = val);
            },
            onSubmitted: (_) => _checkSpell(),
            decoration: InputDecoration(
              hintText: _phase == SpellPhase.type ? 'type the word…' : '',
              enabled: _phase == SpellPhase.type)),
        ],
        if (_phase == SpellPhase.done) ...[
          const SizedBox(height: 12), _buildFeedback(word),
        ],
      ]),
    );
  }

  Widget _buildBlanks(String word) => Wrap(spacing: 8,
    children: List.generate(word.length, (i) {
      final typed = _typedValue;
      Color borderColor = AppColors.border2;
      Color textColor = AppColors.textPrimary;
      String display = '';
      if (i < typed.length) {
        display = typed[i];
        if (_phase == SpellPhase.done) {
          final ok = i < word.length && typed[i] == word[i];
          borderColor = ok ? AppColors.green : AppColors.red;
          textColor = ok ? AppColors.green : AppColors.red;
        }
      } else if (i == typed.length && _phase == SpellPhase.type) {
        borderColor = AppColors.accent;
      }
      if (_phase == SpellPhase.done && i >= typed.length) {
        display = word[i]; borderColor = AppColors.red; textColor = AppColors.red;
      }
      return Column(mainAxisSize: MainAxisSize.min, children: [
        SizedBox(width: 30, child: Text(display, textAlign: TextAlign.center,
          style: GoogleFonts.spaceMono(color: textColor,
            fontSize: 20, fontWeight: FontWeight.w700))),
        Container(height: 2, width: 28,
          decoration: BoxDecoration(color: borderColor,
            borderRadius: BorderRadius.circular(1))),
      ]);
    }));

  Widget _buildFeedback(String word) {
    final ok = _typedValue == word;
    return Text(ok ? '✓ Correct!' : '✗ It\'s "$word"',
      style: GoogleFonts.inter(
        color: ok ? AppColors.green : AppColors.red,
        fontSize: 15, fontWeight: FontWeight.w700));
  }

  Widget _buildSpellControls() {
    String btnLabel;
    if (_phase == SpellPhase.show) btnLabel = "I'm Ready";
    else if (_phase == SpellPhase.type) btnLabel = 'Submit';
    else btnLabel = _idx + 1 < _total ? 'Next Word ›' : 'See Results';
    return Row(mainAxisAlignment: MainAxisAlignment.center, children: [
      ElevatedButton(onPressed: _nextWord,
        style: ElevatedButton.styleFrom(backgroundColor: AppColors.accent,
          foregroundColor: Colors.white,
          padding: const EdgeInsets.symmetric(horizontal: 28, vertical: 15),
          shape: const StadiumBorder(), elevation: 0, minimumSize: const Size(0, 52)),
        child: Text(btnLabel,
          style: GoogleFonts.inter(fontSize: 15, fontWeight: FontWeight.w700))),
      const SizedBox(width: 10),
      OutlinedButton(onPressed: _restartGame,
        style: OutlinedButton.styleFrom(foregroundColor: AppColors.textSub,
          side: const BorderSide(color: AppColors.border2),
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 15),
          shape: const StadiumBorder(), minimumSize: const Size(0, 52)),
        child: Text('End Quiz',
          style: GoogleFonts.inter(fontSize: 15, fontWeight: FontWeight.w700))),
    ]);
  }

  Widget _buildSpellResult() {
    final emoji = _pct >= 90 ? '🏆' : _pct >= 70 ? '🌟' : _pct >= 50 ? '👍' : '📖';
    final msg = _pct >= 90 ? 'Spelling Champion!' : _pct >= 70 ? 'Well Done!'
      : _pct >= 50 ? 'Good Effort!' : 'Keep Studying!';
    return ScaleTransition(scale: _resultScale,
      child: Container(
        width: double.infinity, padding: const EdgeInsets.all(24),
        decoration: BoxDecoration(color: AppColors.card,
          borderRadius: BorderRadius.circular(22),
          border: Border.all(color: AppColors.green, width: 1.5)),
        child: Column(children: [
          Text(emoji, style: const TextStyle(fontSize: 36)),
          const SizedBox(height: 6),
          Text(msg, style: GoogleFonts.inter(
            color: AppColors.textPrimary, fontSize: 19, fontWeight: FontWeight.w800)),
          const SizedBox(height: 10),
          Text('$_pct%', style: GoogleFonts.spaceMono(
            color: AppColors.green, fontSize: 56, fontWeight: FontWeight.w700, height: 1)),
          Text('$_score / $_total correct',
            style: GoogleFonts.inter(color: AppColors.textSub, fontSize: 11)),
          const SizedBox(height: 14),
          Row(children: [
            _rStat('$_score', 'CORRECT', AppColors.accent),
            const SizedBox(width: 7),
            _rStat('${_total - _score}', 'WRONG', AppColors.red),
            const SizedBox(width: 7),
            _rStat('$_streak', 'FINAL STREAK', AppColors.yellow),
          ]),
          const SizedBox(height: 18),
          Row(mainAxisAlignment: MainAxisAlignment.center, children: [
            ElevatedButton(onPressed: _startGame,
              style: ElevatedButton.styleFrom(backgroundColor: AppColors.accent,
                foregroundColor: Colors.white,
                padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 14),
                shape: const StadiumBorder(), elevation: 0, minimumSize: const Size(0, 50)),
              child: Text('Play Again',
                style: GoogleFonts.inter(fontSize: 14, fontWeight: FontWeight.w700))),
            const SizedBox(width: 8),
            OutlinedButton(onPressed: _restartGame,
              style: OutlinedButton.styleFrom(foregroundColor: AppColors.textSub,
                side: const BorderSide(color: AppColors.border2),
                padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
                shape: const StadiumBorder(), minimumSize: const Size(0, 50)),
              child: Text('Change Level',
                style: GoogleFonts.inter(fontSize: 14, fontWeight: FontWeight.w700))),
          ]),
        ]),
      ));
  }

  Widget _rStat(String val, String label, Color color) => Expanded(
    child: Container(
      padding: const EdgeInsets.symmetric(vertical: 10, horizontal: 6),
      decoration: BoxDecoration(color: AppColors.surface,
        borderRadius: BorderRadius.circular(9)),
      child: Column(children: [
        Text(val, style: GoogleFonts.spaceMono(
          color: color, fontSize: 18, fontWeight: FontWeight.w700)),
        const SizedBox(height: 2),
        Text(label, textAlign: TextAlign.center,
          style: GoogleFonts.inter(color: AppColors.textSub, fontSize: 9)),
      ])));

  Widget _buildStartButton() => Center(child: ElevatedButton.icon(
    onPressed: _startGame,
    icon: const Icon(Icons.play_arrow_rounded, size: 18),
    label: Text('Start Quiz',
      style: GoogleFonts.inter(fontSize: 15, fontWeight: FontWeight.w700)),
    style: ElevatedButton.styleFrom(
      backgroundColor: AppColors.accent, foregroundColor: Colors.white,
      padding: const EdgeInsets.symmetric(horizontal: 32, vertical: 15),
      shape: const StadiumBorder(), elevation: 0, minimumSize: const Size(0, 52))));
}
```

---

**To run:**
```bash
flutter pub get
flutter run
```
