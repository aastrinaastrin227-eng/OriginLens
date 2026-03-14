# OriginLens — Forensic Analysis System

## 📋 Project Overview

OriginLens is a client-side forensic analysis system that detects the origin and authenticity of digital media. It analyzes both images and text to identify whether content is authentic, AI-generated, or has been manipulated.

**Core Capabilities:**
- **Image Analysis**: Detects AI-generated images, watermarks, and metadata tampering
- **Text Analysis**: Identifies AI-generated text through linguistic pattern analysis
- **Digital Forensics**: Validates C2PA signatures, extracts GPS metadata, and performs pixel-level analysis
- **Multi-Concept Framework**: Validates across three independent forensic concepts

## 🏗 Architecture Overview

### File Structure
```
c:\vss\orgilens ol sof\
├── src/
│   ├── index.html              # Main entry point (modular, imports all modules)
│   ├── css/
│   │   └── styles.css          # Complete styling (800+ lines)
│   └── js/
│       ├── utils.js            # Utility functions (EXIF parser, GPS converter, helpers)
│       ├── logic.js            # Core forensic algorithms (pixel analysis, AI scoring)
│       ├── ui.js               # UI component builders and canvas visualizations
│       └── main.js             # Application orchestration and event handlers
└── orl.html                    # Original monolithic version (kept as reference)
```

### Dependency Graph

```
main.js (Application Layer)
  ├── logic.js (Forensic Algorithms)
  ├── ui.js (UI Builders & Visualizations)
  │   └── utils.js (Helper Functions)
  └── utils.js (Helper Functions)

styles.css (Styling - imported in index.html)
```

### Module Responsibilities

| File | Responsibility | Lines | Key Functions |
|------|-----------------|-------|----------------|
| **styles.css** | All CSS styling, animations, responsive design | 800+ | CSS variables, grid layout, theme |
| **utils.js** | Reusable helper functions, binary data parsing | 150+ | EXIF reader, GPS converter, file utilities |
| **logic.js** | Core forensic analysis algorithms | 350+ | Pixel analysis, AI scoring, text analysis |
| **ui.js** | UI component generation and canvas visualizations | 400+ | Metadata grids, radar charts, visualizations |
| **main.js** | Application state, events, orchestration | 500+ | Analysis workflow, tab manager, event handlers |
| **index.html** | DOM structure and module imports | 400 | Entry point, HTML markup |

---

## 📦 Module Guide

### 1. `src/css/styles.css` — Styling & Theme

**Purpose:** Complete application styling with CSS variables, animations, and responsive layout.

**Key Features:**
- **CSS Variables** for theme colors:
  - `--accent`: Primary accent color (cyan/teal)
  - `--danger`: Alert/AI probability color (red/orange)
  - `--safe`: Safe/authentic color (green)
  - `--muted`: Secondary text color
- **Grid Layout**: 2-column responsive layout that stacks on mobile
- **Animations**: Fade-ins, scale effects for visual feedback
- **Component Styles**: Panels, buttons, badges, grids, tabs, modals
- **Dark Theme**: System-wide dark theme with high contrast

**Key CSS Classes:**
- `.panel` — Content container with border and padding
- `.badge` — Status indicators (CONCEPT 1, etc.)
- `.check-list`, `.check-row` — Multi-line verification displays
- `.meta-grid` — 2-column data grid for metadata
- `.meter-bar` — Score/progress bars with color coding
- `.alert-strip` — Alert banners (warn/error/info)
- `.concept-tabs` — Tab navigation for result sections

---

### 2. `src/js/utils.js` — Utility Functions

**Purpose:** Helper functions for EXIF parsing, GPS conversion, file handling, and UI overlays.

#### Function Reference

##### `readExifFromArrayBuffer(arrayBuffer)`
**Description:** Binary JPEG parser that extracts EXIF metadata without external libraries.

**Parameters:**
- `arrayBuffer` (ArrayBuffer): Raw JPEG file bytes

**Returns:** Object with:
- `make` (string): Camera manufacturer
- `model` (string): Camera model
- `datetime` (string): Photo timestamp
- `gpsLatitude` (number): GPS latitude (decimal)
- `gpsLongitude` (number): GPS longitude (decimal)
- `gpsAltitude` (number): GPS altitude in meters
- `orientation` (number): Image rotation (1-8)
- `xResolution`, `yResolution`: DPI values
- `software` (string): Processing software name
- `whiteBalance` (number): WB indicator

**Algorithm:**
1. Scans JPEG byte stream for EXIF marker (0xFFE1)
2. Creates DataView for safe binary reading
3. Iterates through TIFF IFD (Image File Directory) entries
4. Converts IFD tag numbers to metadata fields
5. Handles GPS coordinate conversion (DMS → decimal)

**Example:**
```javascript
const fileInput = document.getElementById('file-input');
const file = fileInput.files[0];
const arrayBuffer = await file.arrayBuffer();
const exifData = readExifFromArrayBuffer(arrayBuffer);
console.log(exifData.make, exifData.gpsLatitude);
```

##### `dmsToDecimal(degrees, minutes, seconds, direction)`
**Description:** Converts GPS coordinates from DMS (Degrees/Minutes/Seconds) to decimal format.

**Parameters:**
- `degrees` (number): Degree component
- `minutes` (number): Minute component
- `seconds` (number): Second component
- `direction` (string): 'N'|'S'|'E'|'W'

**Returns:** (number) Decimal coordinate (-180 to 180 for longitude, -90 to 90 for latitude)

**Formula:**
```
decimal = degrees + (minutes / 60) + (seconds / 3600)
if (direction in ['S', 'W']): decimal = -decimal
```

##### `showLoadingOverlay(steps)`
**Description:** Displays animated loading overlay with step-by-step progress indication.

**Parameters:**
- `steps` (string[]): Array of step descriptions

**Behavior:**
- Shows progress ring animation
- Displays each step sequentially with fade effect
- Automatically hides when `hideLoadingOverlay()` is called

##### `hideLoadingOverlay()`
**Description:** Removes loading overlay and transitions to results view.

##### `downloadFile(data, filename, mimeType)`
**Description:** Triggers browser download of text/blob data.

**Parameters:**
- `data` (string | Blob): Content to download
- `filename` (string): Downloaded file name
- `mimeType` (string): MIME type (default: 'text/plain')

---

### 3. `src/js/logic.js` — Forensic Analysis Algorithms

**Purpose:** Core forensic algorithms for pixel analysis, AI detection, and text analysis.

#### Image Analysis Functions

##### `analyzePixels(imgElement)`
**Description:** Performs comprehensive pixel-level analysis on image.

**Parameters:**
- `imgElement` (HTMLImageElement): Loaded image element

**Returns:** Object containing:
```javascript
{
  // LSB Watermark Analysis
  lsbRatio: number,           // Ratio of LSB bits set (0-1)
  lsbDeviation: number,       // Std dev of LSB patterns
  
  // Noise Metrics
  avgNoise: number,           // Average adjacent-pixel difference
  colorDiversity: number,     // Entropy of color distribution
  
  // GAN Detection
  periodicityScore: number,   // Autocorrelation score (0-1)
  
  // Channel Statistics
  rStd, gStd, bStd: number,  // Std dev per color channel
  
  // Error Level Analysis
  elaScore: number,          // Compression artifact indicator
  
  // Image Dimensions
  width: number,
  height: number,
  
  // Canvas for Visualization
  rawCanvas: HTMLCanvasElement
}
```

**Algorithm Details:**

1. **LSB Watermark Detection**
   - Reads pixel data via canvas context
   - Extracts least significant bit (LSB) of each pixel channel
   - Calculates ratio of LSB=1 vs LSB=0 (authentic ≈ 0.5)
   - Computes std deviation across 8x8 blocks
   - Structured watermarks show deviation > 0.03; random noise ≈ 0.015

2. **Noise Analysis**
   - Calculates Euclidean distance between adjacent pixels
   - High noise (avgNoise > 8) indicates natural camera grain
   - Low noise indicates possible AI generation or heavy processing

3. **GAN Periodicity Detection**
   - Autocorrelation on discrete cosine transform (DCT)
   - Generative models produce periodic patterns in frequency domain
   - Score > 0.6 suggests AI generation

4. **Channel Statistics**
   - Calculates standard deviation of R, G, B channels independently
   - Symmetric channels (rStd ≈ gStd ≈ bStd) can indicate processing
   - Natural images show asymmetric channel distributions

5. **Error Level Analysis (ELA)**
   - Simulates JPEG recompression and measures error
   - Edited regions show higher error levels
   - Returns score 0-100 (lower = less recompression history)

##### `calcAIScore(exifData, pixelData, fileInfo)`
**Description:** Calculates probability image is AI-generated.

**Parameters:**
- `exifData` (object): Extracted EXIF metadata
- `pixelData` (object): Result from analyzePixels()
- `fileInfo` (object): {name, size, type}

**Returns:**
```javascript
{
  score: number,              // 0-100 (higher = more likely AI)
  reasons: string[]           // Array of scoring reasons
}
```

**Scoring Algorithm:**

| Factor | Points | Condition |
|--------|--------|-----------|
| **Metadata Absence** | | |
| No camera make | +20 | EXIF missing |
| No timestamp | +20 | EXIF missing |
| No GPS data | +10 | Optional |
| **Pixel Anomalies** | | |
| Low noise | +15 | avgNoise < 3 |
| High periodicity | +20 | periodicityScore > 0.6 |
| Channel symmetry | +10 | (rStd - gStd) < 2 |
| LSB abnormality | +15 | lsbDeviation < 0.015 |
| **Filename Indicators** | | |
| AI tool references | +5 | Name contains "midjourney", "dall-e", etc. |
| **Maximum Score** | **100** | Sum of all factors |

**Confidence Tiers:**
- 0-25: **LIKELY AUTHENTIC** (natural photo with metadata)
- 26-50: **UNCERTAIN** (some anomalies present)
- 51-75: **SUSPICIOUS** (multiple AI indicators)
- 76-100: **LIKELY AI-GENERATED** (strong AI signatures)

##### `calcWatermarkScore(exifData, pixelData)`
**Description:** Detects invisible watermarks in image.

**Parameters:**
- `exifData` (object): EXIF metadata
- `pixelData` (object): Result from analyzePixels()

**Returns:**
```javascript
{
  score: number,      // 0-99
  found: boolean      // true if watermark detected
}
```

**Detection Logic:**

| Indicator | Score | Condition |
|-----------|-------|-----------|
| LSB Deviation Low | +60 | lsbDeviation < 0.015 (structured pattern) |
| C2PA Signature | +30 | "c2pa" in software field |
| Adobe Product | +15 | EXIF software in Adobe family |
| GPS Data Present | +5 | Geolocation data embedded |
| **Maximum Score** | **99** | Sum of factors |

---

#### Text Analysis Functions

##### `analyzeText(textContent)`
**Description:** Performs 4-technique linguistic analysis on text.

**Parameters:**
- `textContent` (string): Text to analyze

**Returns:**
```javascript
{
  score: number,              // 0-100 (higher = more likely AI)
  
  // Individual Technique Scores
  burstiness: number,         // -1 to 1 ratio
  ngramScore: number,         // 0-100
  punctScore: number,         // 0-100
  readabilityScore: number,   // 0-100
  
  // Derived Metrics
  fillerWordRatio: number,    // Filler word density
  uniformityScore: number,    // Sentence length variance
  
  // Detail Breakdown
  techniques: {
    burstiness: {...},
    ngrams: {...},
    punctuation: {...},
    readability: {...}
  }
}
```

**TECHNIQUE 1: BURSTINESS ANALYSIS**

**Concept:** Human writing has variable sentence lengths (bursty); AI tends to write uniformly.

**Formula:**
```
sentenceLengths = [words in sentence 1, words in sentence 2, ...]
μ (mean) = average(sentenceLengths)
σ (std) = stdev(sentenceLengths)
burstiness = (σ - μ) / (σ + μ)
```

**Interpretation:**
- `burstiness > 0.2`: Human-like variability ✓
- `burstiness between -0.1 and 0.1`: AI-like uniformity ✗
- `burstiness < -0.2`: Suspiciously uniform ✗

**Example:**
```
Human: "I went to the store. It was crowded. I bought milk."
  → Lengths: [5, 3, 4] → σ=0.82, μ=4 → burstiness = -0.19 (bursty)

AI: "The store was busy with many customers. I purchased milk products."
  → Lengths: [8, 7] → σ=0.5, μ=7.5 → burstiness = -0.88 (uniform)
```

**TECHNIQUE 2: N-GRAM ANALYSIS**

**Concept:** AI models display characteristic phrase usage (e.g., "in order to", "it is important to").

**Method:**
1. Identify 26 AI-characteristic n-gram phrases:
   - "in order to"
   - "it is important to"
   - "furthermore"
   - "in conclusion"
   - "as mentioned previously"
   - ... (24 more patterns)

2. Count occurrences per 100 words
3. Score based on density:
   - 0 occurrences: 0/100 (likely human)
   - 1-2 per 100: 30-50/100 (borderline)
   - 3+ per 100: 80-100/100 (likely AI)

**Example:**
```
Text: "In order to achieve better results, it is important to consider..."
  → Found "in order to" and "it is important to"
  → 2 occurrences in ~20 words (~10 per 100)
  → Score: 60-70 (AI-likely)
```

**TECHNIQUE 3: PUNCTUATION ANALYSIS**

**Concept:** AI avoids complex punctuation (em-dashes, ellipses) and contractions; uses formal structure.

**Metrics:**

| Feature | Human Weight | AI Weight |
|---------|--------------|-----------|  
| Em-dashes (—) | +0 (common) | +15 (rare) |
| Ellipses (...) | +0 (common) | +15 (rare) |
| Contractions (can't, don't) | +0 (common) | +20 (rare) |
| Sentences starting with "And"/"But" | +0 (natural) | +10 (formal) |
| Lack of multiple punctuation (!? or ?!) | +0 (natural) | +10 (avoids) |

**Score Calculation:**
```
score = 0
if (emdashCount < expectedForHuman): score += 8
if (ellipsisCount < expectedForHuman): score += 8
if (contractionRatio < 0.05): score += 12  // < 5% is AI-like
if (coordConjCount > threshold): score += 7 // Too few "And/But" starters
score = min(100, score)
```

**Example:**
```
Human: "I can't believe it...—honestly, it was amazing!"
  → em-dashes: 1, ellipses: 1, contractions: 1 → lower score (human)

AI: "It is not possible to overstate the importance of this concept. Furthermore..."
  → em-dashes: 0, ellipses: 1, contractions: 0 → higher score (AI)
```

**TECHNIQUE 4: READABILITY METRICS**

**Concept:** AI targets specific readability grades; humans vary naturally.

**A. Flesch Reading Ease**

```
Formula: 206.835 - 1.015(words/sentences) - 84.6(syllables/words)

Interpretation:
  90-100: Very easy (5th grade)
  80-90:  Easy (6th grade)
  70-80:  Fairly easy (7th grade)
  60-70:  Standard (8th-9th grade) ← AI targets here
  50-60:  Fairly difficult (10-12th grade)
  30-50:  Difficult (college)
  0-30:   Very difficult (college grad)

AI Signature: Score of 60-70 consistently
Human Signature: Score varies (40-80 range) based on context
```

**B. Gunning Fog Index**

```
Formula: 0.4 * [words/sentences + 100 * (complexWords/words)]
where complexWords = words with 3+ syllables

Interpretation:
  6-9:     Easy (6th-9th grade)
  10-12:   Standard (10th-12th grade) ← AI targets here
  13-15:   College
  16+:     Graduate

AI Signature: Score of 10-13 consistently
```

**C. SMOG Grade**

```
Formula: 1.0430 * sqrt(polysyllables * 30 / sentences) + 3.1291
where polysyllables = words with 3+ syllables

Interpretation: Grade level interpretation (same as Gunning Fog)
AI Signature: Consistent score in 10-13 range
```

**Readability Score:**
```
If (flesch is 60-70 AND gunning is 10-13 AND SMOG is 10-13):
  score = 80-100 (high confidence AI)
else if (metrics vary widely):
  score = 0-20 (likely human)
else:
  score = 40-60 (uncertain)
```

---

### 4. `src/js/ui.js` — UI Components & Visualizations

**Purpose:** Dynamic UI generation and canvas-based visualizations.

#### Metadata Display Functions

##### `buildMetaGrid(exifData)`
**Description:** Generates 2-column grid of EXIF metadata.

**Parameters:**
- `exifData` (object): Result from readExifFromArrayBuffer()

**Returns:** (HTMLElement) Formatted grid container

**Example Output:**
```
Camera Make          Canon EOS 5D Mark IV
Camera Model         Canon EOS 5D Mark IV
Date/Time            2024-01-15 14:32:45
Software             Adobe Lightroom 6.0
Orientation         1 (Normal)
X Resolution        72 DPI
Y Resolution        72 DPI
```

##### `buildGPSGrid(exifData)`
**Description:** Displays GPS coordinates with altitude.

**Returns:** (HTMLElement) GPS data grid

##### `buildSigChain(exifData)`
**Description:** Shows digital signature chain with C2PA validation status.

**Returns:** (HTMLElement) Signature chain visualization with checkmarks

##### `buildCheckList(checks)`
**Description:** Multi-row verification display.

**Parameters:**
- `checks` (array): Array of {icon, text, value, status} objects
  - `status` (string): 'pass'|'fail'|'warn'|'info'

**Returns:** (HTMLElement) Styled check list

---

#### Analysis Result Functions

##### `buildPixelStats(pixelData)`
**Description:** Creates stat grid from pixel analysis results.

**Parameters:**
- `pixelData` (object): Result from analyzePixels()

**Returns:** (HTMLElement) Grid showing:
- LSB Ratio
- LSB Deviation
- Avg Noise Level
- Color Diversity
- Periodicity Score
- Channel Std Dev (R/G/B)

##### `buildWMStats(wmScore)`
**Description:** Displays watermark detection statistics.

##### `buildForensicReport(analysisResult)`
**Description:** Generates text-based forensic report for export.

**Returns:** (string) Plaintext report with all analysis results

##### `buildTechniqueCards(textAnalysis)`
**Description:** Creates visual cards for text analysis techniques.

**Parameters:**
- `textAnalysis` (object): Result from analyzeText()

**Returns:** (HTMLElement) 4 cards showing:
1. Burstiness ratio and interpretation
2. N-gram frequency and AI phrases found
3. Punctuation analysis and missing features
4. Readability metrics (Flesch, Gunning, SMOG)

---

#### Canvas Visualization Functions

##### `drawWMVisualization(canvas, pixelData, originalImg)`
**Description:** Visualizes LSB patterns with color amplification.

**Algorithm:**
1. Extracts LSB of each pixel's blue channel (C2PA uses blue)
2. Amplifies LSB signal (invisible → visible)
3. Colors structured patterns (watermark) vs. random patterns
4. Renders side-by-side: LSB heatmap + original

**Color Coding:**
- **Red**: High LSB bit density (possible watermark)
- **Blue**: Low LSB bit density
- **Green**: Transition regions

##### `drawELA(canvas, imgElement)`
**Description:** Error Level Analysis visualization.

**Algorithm:**
1. Loads original image into canvas
2. Compresses with 90% JPEG quality
3. Decompresses and calculates pixel differences
4. Higher difference regions = likely edited areas
5. Renders as heatmap (cold → hot indicates compression errors)

**Interpretation:**
- **Cool colors (blue)**: Natural, uncompressed areas
- **Warm colors (red)**: Edited or recompressed areas

##### `drawRadar(canvasId, textAnalysis)`
**Description:** 6-axis radar chart for text analysis results.

**Parameters:**
- `canvasId` (string): Canvas element ID
- `textAnalysis` (object): Result from analyzeText()

**Axes (360° / 6 = 60° apart):**
1. **Burstiness** (0-100): Variable sentence length
2. **N-grams** (0-100): AI phrase absence
3. **Punctuation** (0-100): Complex punctuation usage
4. **Readability** (0-100): Variable readability metrics
5. **Filler Words** (0-100): Low filler word ratio
6. **Uniformity** (0-100): Sentence length diversity

**Canvas Algorithm:**
```javascript
for (let axis = 0; axis < 6; axis++) {
  angle = (axis * Math.PI / 3) - Math.PI / 2
  
  // Draw axis line
  x = centerX + maxRadius * cos(angle)
  y = centerY + maxRadius * sin(angle)
  drawLine(centerX, centerY, x, y)
  
  // Plot data point
  radius = score * maxRadius / 100
  x = centerX + radius * cos(angle)
  y = centerY + radius * sin(angle)
  dataPoints.push({x, y})
}

// Connect data points to form shape
drawPolygon(dataPoints, fillColor='rgba(0,255,255,0.3)', strokeColor='cyan')
```

**Interpretation:**
- **Large area**: More human-like score (high values across axes)
- **Small area**: More AI-like score (low values across axes)
- **Irregular shape**: Mixed signals, inconclusive result

---

### 5. `src/js/main.js` — Application Orchestration

**Purpose:** State management, event handling, and analysis workflow.

#### State Management

```javascript
// Global State
let currentFile = null;           // Currently loaded file
let currentType = 'image';        // 'image' or 'text'
let analysisResult = null;        // {conceptX: {...}, verdict: {...}}
```

#### Type Selection

##### `setType(type)`
**Description:** Switches between image and text analysis modes.

**Parameters:**
- `type` (string): 'image' or 'text'

**Behavior:**
1. Updates `currentType` global
2. Toggles visibility of input sections
3. Clears previous input
4. Updates button states

---

#### File Handling

##### `handleFile(event)`
**Description:** File input change handler.

**Logic:**
1. Extracts file from input/drop
2. Validates file type
3. Creates FileReader
4. Reads as ArrayBuffer (for EXIF parsing)
5. Calls `processFile()`
6. Enables analyze button

##### `processFile(file)`
**Description:** Prepares file for analysis.

**For Images:**
1. Extracts EXIF with readExifFromArrayBuffer()
2. Displays preview with file info
3. Enables analyze button

**For Text:**
1. Reads text via FileReader
2. Populates textarea
3. Enables analyze button

---

#### Analysis Orchestration

##### `runAnalysis()`
**Description:** Main analysis entry point.

**Workflow:**

```javascript
async runAnalysis() {
  // 1. Show loading overlay with progress steps
  steps = ['Extracting metadata...', 'Analyzing pixels...', 'Calculating scores...']
  showLoadingOverlay(steps)
  
  // 2. Route based on type
  if (currentType === 'image') {
    renderImageResults()
  } else {
    renderTextResults()
  }
  
  // 3. Hide loading, show results
  hideLoadingOverlay()
  showTab('c1')  // Show first concept tab
}
```

##### `renderImageResults()`
**Description:** Executes complete image forensic analysis.

**Process:**

```
1. Load image into canvas
2. analyzePixels() → pixelData {lsbRatio, avgNoise, periodicityScore, ...}
3. calcAIScore(exifData, pixelData) → {score, reasons}
4. calcWatermarkScore(exifData, pixelData) → {score, found}
5. Generate verdicts for each concept
6. Render UI sections:
   - Concept 1 (Digital Signature): metadata + checks
   - Concept 2 (Watermark): LSB visualization + checks
   - Concept 3 (Pixel Forensics): ELA + AI score + checks
7. Set overall verdict (AI/Real/Uncertain based on consensus)
```

**Concept Verdicts:**

**CONCEPT 1 - Digital Signature:**
- Status "PASS" if: EXIF present AND timestamp exists
- Status "FAIL" if: EXIF stripped or corrupted
- Checks shown: Camera make, model, datetime, software, signature chain

**CONCEPT 2 - Watermark:**
- Score: 0-99 from calcWatermarkScore()
- Status "DETECTED" if: score > 50
- Status "NOT DETECTED" if: score < 50
- Visualization: LSB pattern heatmap

**CONCEPT 3 - Pixel Forensics:**
- AI Score: 0-100 from calcAIScore()
- Status: "AI-GENERATED" (score > 75), "SUSPICIOUS" (50-75), "AUTHENTIC" (< 50)
- Visualization: ELA heatmap showing edit regions

**Overall Verdict:**
```javascript
if (concept3AIScore > 75) {
  verdict = 'AI-GENERATED'
  color = 'danger'
} else if (concept3AIScore > 50 OR concept1Status === 'FAIL') {
  verdict = 'UNCERTAIN'
  color = 'warn'
} else {
  verdict = 'AUTHENTIC'
  color = 'safe'
}
```

##### `renderTextResults()`
**Description:** Executes complete text forensic analysis.

**Process:**

```
1. Get text from textarea
2. analyzeText() → {score, burstiness, ngramScore, ...}
3. Generate verdict:
   - score > 75: "AI-GENERATED"
   - 50-75: "UNCERTAIN"
   - < 50: "LIKELY HUMAN-WRITTEN"
4. Render UI:
   - Radar chart (6 axes)
   - Technique cards (4 techniques)
   - Detailed metrics
```

---

#### Tab Navigation

##### `showTab(tabId)`
**Description:** Shows specified result tab, hides others.

**Parameters:**
- `tabId` (string): 'c1'|'c2'|'c3'|'report'

---

#### Export

##### `downloadReport()`
**Description:** Generates and downloads forensic report as text file.

**Algorithm:**
1. Calls buildForensicReport(analysisResult)
2. Creates Blob with plaintext content
3. Calls downloadFile() to trigger browser download
4. Filename: `forensic_report_TIMESTAMP.txt`

---

## 🔄 Complete Analysis Flow

### Image Analysis Flow

```
User selects image
  ↓
File input → preview image
  ↓
Click "INITIATE FORENSIC ANALYSIS"
  ↓
showLoadingOverlay() displays steps
  ↓
Load image into hidden canvas
  ↓
readExifFromArrayBuffer(file)
  → extracts: camera, timestamp, GPS, software, orientation
  ↓
analyzePixels(imgElement)
  → calculates: LSB, noise, periodicity, channel stats, ELA
  ↓
calcAIScore(exifData, pixelData, fileInfo)
  → probability image is AI-generated (0-100)
  ↓
calcWatermarkScore(exifData, pixelData)
  → detectsC2PA watermark (0-99)
  ↓
Generate 3 concept verdicts:
  1. Digital Signature: PASS/FAIL (EXIF validation)
  2. Watermark: DETECTED/NOT (LSB analysis)
  3. Pixel Forensics: AI/Real/Uncertain (score-based)
  ↓
Set overall verdict: AI-GENERATED / UNCERTAIN / AUTHENTIC
  ↓
hideLoadingOverlay()
  ↓
Render all three concept tabs with:
  - Verdict box
  - Metadata grids
  - Signature chain
  - Score meters
  - Canvas visualizations (LSB, ELA)
  - Check lists
  ↓
User can switch tabs, view different analyses, download report
```

### Text Analysis Flow

```
User pastes text
  ↓
Click "INITIATE FORENSIC ANALYSIS"
  ↓
showLoadingOverlay() displays steps
  ↓
analyzeText(textContent)
  → Technique 1: burstiness (sentence length variance)
  → Technique 2: n-grams (AI phrase detection)
  → Technique 3: punctuation (complex punctuation usage)
  → Technique 4: readability (Flesch, Gunning, SMOG scores)
  → Overall score (0-100)
  ↓
Generate verdict:
  score > 75: "AI-GENERATED"
  50-75: "UNCERTAIN"
  < 50: "LIKELY HUMAN-WRITTEN"
  ↓
hideLoadingOverlay()
  ↓
Render results:
  - Verdict box
  - Radar chart (6 axes)
  - 4 technique cards with:
    * Burstiness: ratio and interpretation
    * N-grams: found phrases and density
    * Punctuation: missing features analysis
    * Readability: 3-metric scores
  - Overall score meter
  ↓
User can download report or clear for new analysis
```

---

## 🚀 Running the Application

### Method 1: Local File (Direct Open)
```bash
# Navigate to workspace
cd c:\vss\orgilens ol sof\src

# Open index.html in browser
# (Most modern browsers allow local file access for JS/CSS imports)
```

### Method 2: Local Server (Recommended)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server .

# Using Ruby
ruby -run -ehttpd . -p8000
```

Then open: `http://localhost:8000/index.html`

### Module Import Order in index.html
```html
<!-- 1. Import CSS first -->
<link rel="stylesheet" href="css/styles.css">

<!-- 2. Import JS modules in dependency order -->
<script src="js/utils.js"></script>      <!-- No dependencies -->
<script src="js/logic.js"></script>      <!-- Depends on utils.js -->
<script src="js/ui.js"></script>         <!-- Depends on utils.js -->
<script src="js/main.js"></script>       <!-- Depends on logic.js, ui.js, utils.js -->
```

This order ensures all dependencies are loaded before use.

---

## 📊 Forensic Concepts Explained

### Concept 1: Digital Signature + C2PA Validation

**Purpose:** Verify image authenticity through metadata chain.

**What it checks:**
- ✓ Camera manufacturer and model (indicates real device)
- ✓ Timestamp presence (shot when claimed)
- ✓ C2PA digital signature (cryptographic proof)
- ✓ Software tags (processing history)
- ✓ GPS geolocation (can verify location consistency)

**Key Insight:**
AI-generated images lack real camera EXIF data. They may have fabricated metadata or none at all.

---

### Concept 2: Invisible Watermark (LSB Steganography)

**Purpose:** Detect C2PA/Adobe watermarks embedded in LSB channel.

**How it works:**
1. LSB = Least Significant Bit (least visible to human eye)
2. C2PA embeds signature in blue channel LSB
3. Watermark shows ~50% LSB ratio (structured pattern)
4. Natural images show ~50% LSB ratio (random)
5. BUT structured watermark has 3-5x higher deviation

**Forensic Indicators:**
- LSB deviation < 0.015: Watermark detected
- LSB deviation > 0.03: Natural grain
- Regular LSB pattern: C2PA signature found

---

### Concept 3: Pixel Forensics + AI Detection

**Purpose:** Detect statistical anomalies indicating AI generation.

**AI Generation Signatures:**

1. **Noise Profile**
   - Real cameras: 5-12 noise standard deviation
   - AI models: 0-2 (too smooth, "plastic" appearance)

2. **Channel Correlation**
   - Natural image: R, G, B channels have different std devs
   - AI model: Often symmetric R≈G≈B (overly balanced)

3. **Periodicity**
   - Natural image: Random DCT coefficient distribution
   - Diffusion models: Periodic patterns (batch processing artifacts)
   - GANs: Checkboard artifacts (transposed convolution)

4. **Compression History**
   - Real camera: Consistent JPEG artifacts
   - AI + edited: Mismatched compression levels (ELA shows hot spots)

5. **Color Distribution**
   - Natural photo: Bimodal distribution (objects + background)
   - AI: Smoother, more uniform distribution

---

## 🧮 Algorithm Details & Formulas

### Text Analysis Formulas

#### Burstiness Formula
```
sentenceLengths = lengths of each sentence in words
μ = mean(sentenceLengths)
σ = stdev(sentenceLengths)

burstiness = (σ - μ) / (σ + μ)

Range: -1 (uniform) to +1 (highly variable)
Human typical: > 0.2
AI typical: between -0.2 and +0.2
```

#### Flesch Reading Ease
```
Score = 206.835 - 1.015 × (total_words / total_sentences) 
               - 84.6 × (total_syllables / total_words)

Grade Interpretation:
  90-100: 5th grade
  60-70:  8th-9th grade (AI target)
  0-30:   College graduate
```

#### Gunning Fog Index
```
Score = 0.4 × [(words/sentences) + 100 × (3+syllable_words / words)]

Grade Interpretation:
  10-13:  10th-12th grade (AI target)
  16+:    Graduate level
```

#### SMOG Grade
```
Estimated Grade = 1.0430 × sqrt(polysyllables × 30 / sentences) + 3.1291

where polysyllables = words with 3+ syllables
```

### Image Analysis Formulas

#### LSB Deviation
```
For each 8×8 block of pixels:
  lsb_ratio_block = count(LSB=1) / 64
  
lsbDeviation = stdev(lsb_ratio_block for all blocks)

Interpretation:
  < 0.015: Structured watermark (detected)
  0.015-0.03: Mixed/unclear
  > 0.03: Natural random noise
```

#### AI Probability Score
```
score = 0
if (no camera EXIF): score += 20
if (no timestamp): score += 20
if (no GPS): score += 10
if (avgNoise < 3): score += 15
if (periodicityScore > 0.6): score += 20
if (|rStd - gStd| < 2): score += 10
if (lsbDeviation < 0.015): score += 15
if (elaScore > 80): score += 10

score = min(100, score)
```

---

## 🔧 Development & Customization

### Modifying Forensic Weights

To adjust AI detection sensitivity, edit `src/js/logic.js` > `calcAIScore()`:

```javascript
// Increase AI detection sensitivity
if (pixelData.avgNoise < 3) score += 25;  // Was 15
if (pixelData.periodicityScore > 0.6) score += 25;  // Was 20
```

### Adding Custom N-gram Phrases

Edit `src/js/logic.js` > `analyzeText()` > AI characteristic phrases array:

```javascript
const aiPhrases = [
  'in order to',
  'it is important to',
  'NEW_PHRASE_HERE',  // Add custom phrase
  // ... others
];
```

### Adjusting Color Scheme

Edit `src/css/styles.css` > CSS variables:

```css
:root {
  --accent: #00d4ff;      /* Primary accent (cyan) */
  --danger: #ff3e3e;      /* AI probability (red) */
  --safe: #00ff88;        /* Authentic (green) */
  --muted: #888888;       /* Secondary text */
  --bg: #0a0e27;          /* Background */
  --bg-secondary: #141829;/* Panel background */
}
```

---

## 🐛 Troubleshooting

### Images Not Loading
- Ensure CORS permissions (local files work fine)
- Try local HTTP server instead of file://
- Check browser console for errors

### EXIF Data Not Extracted
- JPEG files may have EXIF stripped
- PNG/WebP don't contain standard EXIF
- Try original camera JPEG files

### Analysis Slow
- Large images (4K+) require more processing
- Canvas pixel operations dominate runtime
- Normal analysis time: 2-5 seconds per image

### Text Analysis Inconsistent
- Syllable counting is approximate
- Different word lists may affect n-gram matching
- Consider text as one of three concepts, not sole verdict

---

## 📝 Summary

**OriginLens** provides comprehensive forensic analysis through:
1. **3 Independent Concepts** — Multiple perspectives reduce false positives
2. **4 Text Techniques** — Linguistic patterns, readability, phrases, punctuation
3. **Advanced Pixel Analysis** — EXIF, watermarks, noise, periodicity, compression
4. **Beautiful Visualization** — Canvas charts, LSB heatmaps, ELA maps, radar charts

**Architecture Benefits:**
- **Modular**: Each responsibility isolated in separate file
- **Maintainable**: Clear function purposes with JSDoc comments
- **Extensible**: Easy to add new analyses or visualizations
- **Understandable**: Logical flow from input → analysis → verdict

---

## 📄 File Inventory

- `src/index.html` — Main entry point (400 lines)
- `src/css/styles.css` — All styling (800+ lines)
- `src/js/utils.js` — Utility functions (150+ lines)
- `src/js/logic.js` — Forensic algorithms (350+ lines)
- `src/js/ui.js` — UI builders (400+ lines)
- `src/js/main.js` — Orchestration (500+ lines)
- `README.md` — This file

**Total Application: ~2,600 lines of well-organized, documented code**
