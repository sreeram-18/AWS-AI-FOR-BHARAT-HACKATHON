# Design Document: AI Kirana Brain

## Overview

AI Kirana Brain is a mobile-first retail intelligence system designed for small kirana stores in India. The system combines AI-powered demand forecasting with voice-based interaction to help shop owners make better inventory and pricing decisions.

The architecture follows a three-tier model:
1. **Mobile App Layer**: Android application with voice interface and offline capabilities
2. **Backend Services Layer**: API gateway, business logic, and data management
3. **AI Engine Layer**: Machine learning models for forecasting and recommendation generation

The system is designed for low-bandwidth environments, supports offline operation, and prioritizes simplicity for users with limited digital literacy.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Mobile App"
        UI[User Interface]
        Voice[Voice Assistant]
        LocalDB[Local SQLite DB]
        Sync[Sync Manager]
    end
    
    subgraph "Backend Services"
        API[API Gateway]
        Auth[Authentication Service]
        DataService[Data Management Service]
        RecService[Recommendation Service]
        NotifService[Notification Service]
    end
    
    subgraph "AI Engine"
        Forecast[Demand Forecasting Model]
        Pricing[Pricing Optimizer]
        Explainer[Explainability Module]
    end
    
    subgraph "External Data"
        Weather[Weather API]
        Festival[Festival Calendar DB]
        Distributor[Distributor APIs]
    end
    
    UI --> Voice
    UI --> LocalDB
    Voice --> UI
    LocalDB --> Sync
    Sync --> API
    
    API --> Auth
    API --> DataService
    API --> RecService
    API --> NotifService
    
    RecService --> Forecast
    RecService --> Pricing
    RecService --> Explainer
    
    DataService --> Weather
    DataService --> Festival
    DataService --> Distributor
```

### Component Responsibilities

**Mobile App Components:**
- **User Interface**: Displays recommendations, insights, and allows data entry
- **Voice Assistant**: Handles speech-to-text and text-to-speech in regional languages
- **Local SQLite DB**: Stores sales data, inventory, and cached recommendations for offline access
- **Sync Manager**: Handles bidirectional sync with backend when connectivity is available

**Backend Service Components:**
- **API Gateway**: Routes requests, handles rate limiting, and manages API versioning
- **Authentication Service**: Manages user sessions, PIN-based auth, and security
- **Data Management Service**: Processes sales/inventory data, integrates external data sources
- **Recommendation Service**: Orchestrates AI Engine calls and formats recommendations
- **Notification Service**: Manages alerts and push notifications

**AI Engine Components:**
- **Demand Forecasting Model**: Time-series forecasting with external factor integration
- **Pricing Optimizer**: Generates pricing and discount recommendations
- **Explainability Module**: Generates human-readable explanations for recommendations

## Components and Interfaces

### Mobile App Interface

**Technology Stack:**
- Platform: Android (API 21+)
- Language: Kotlin
- UI Framework: Jetpack Compose for modern, efficient UI
- Local Database: SQLite with Room persistence library
- Voice: Google Speech-to-Text and Text-to-Speech APIs with regional language support
- Networking: Retrofit with OkHttp for API calls
- Offline Sync: WorkManager for background sync operations

**Key Screens:**
1. Dashboard: Daily summary, top alerts, quick actions
2. Recommendations: List of stocking and pricing suggestions
3. Inventory: Current stock levels with search and filter
4. Sales Entry: Manual entry form and CSV upload
5. Insights: Weekly/monthly performance charts
6. Settings: Language, notifications, sync preferences

**Voice Interface Flow:**
```
User speaks → Speech-to-Text (regional language) → Intent Recognition → 
Action Execution → Response Generation → Text-to-Speech (regional language)
```

### Backend API Interface

**Technology Stack:**
- Runtime: Node.js with Express.js
- Language: TypeScript for type safety
- Database: PostgreSQL for transactional data
- Cache: Redis for session management and frequently accessed data
- Message Queue: RabbitMQ for async processing
- Hosting: Cloud platform (AWS/GCP) with auto-scaling

**Core API Endpoints:**

```typescript
// Authentication
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh

// Sales Data
POST /api/v1/sales/entry
POST /api/v1/sales/bulk-upload
GET /api/v1/sales/history

// Inventory
GET /api/v1/inventory
PUT /api/v1/inventory/:sku
POST /api/v1/inventory/adjust

// Recommendations
GET /api/v1/recommendations/stocking
GET /api/v1/recommendations/pricing
POST /api/v1/recommendations/feedback

// Insights
GET /api/v1/insights/daily
GET /api/v1/insights/weekly

// Sync
POST /api/v1/sync/upload
GET /api/v1/sync/download
```

### AI Engine Interface

**Technology Stack:**
- Language: Python 3.9+
- ML Framework: scikit-learn, Prophet for time-series forecasting
- Deep Learning: TensorFlow/PyTorch for advanced models (if needed)
- API Framework: FastAPI for high-performance ML serving
- Model Storage: MLflow for model versioning and management

**Forecasting Model Architecture:**

The demand forecasting uses an ensemble approach:

1. **Base Model**: Facebook Prophet for time-series forecasting
   - Handles seasonality (daily, weekly, yearly)
   - Robust to missing data
   - Interpretable components

2. **Feature Engineering**:
   - Historical sales (7, 14, 30 day windows)
   - Day of week, day of month
   - Festival indicators (binary flags for upcoming festivals)
   - Weather features (temperature, rainfall, humidity)
   - Product category trends
   - Price changes

3. **Cold-Start Strategy**:
   - Use category-level benchmarks from similar stores
   - Apply collaborative filtering based on store similarity
   - Gradually transition to store-specific models as data accumulates
   - Require minimum 14 days of data before generating SKU-level forecasts

4. **Model Update Frequency**:
   - Retrain models weekly with new data
   - Update forecasts daily using latest trained model
   - A/B test new model versions before full deployment

**Pricing Optimizer Logic:**

```python
def generate_pricing_recommendation(sku, current_price, inventory_age, 
                                    demand_forecast, competitor_prices):
    """
    Generate pricing recommendation based on multiple factors
    """
    # Calculate inventory velocity
    days_of_supply = inventory_level / avg_daily_demand
    
    # Dead stock detection
    if days_of_supply > 30 or inventory_age > expiry_threshold:
        # Aggressive discount to clear
        discount_pct = min(40, (days_of_supply - 30) * 2)
        return {
            'action': 'discount',
            'suggested_price': current_price * (1 - discount_pct/100),
            'reason': 'Clear slow-moving inventory'
        }
    
    # Competitive pricing
    if competitor_prices and current_price > median(competitor_prices) * 1.1:
        return {
            'action': 'price_reduction',
            'suggested_price': median(competitor_prices) * 1.05,
            'reason': 'Match competitive pricing'
        }
    
    # Festival premium
    if upcoming_festival and sku in festival_products:
        return {
            'action': 'maintain_or_increase',
            'suggested_price': current_price * 1.05,
            'reason': 'High demand period approaching'
        }
    
    return {
        'action': 'maintain',
        'suggested_price': current_price,
        'reason': 'Current pricing is optimal'
    }
```

**Explainability Strategy:**

The system generates explanations using a template-based approach with dynamic factor insertion:

```python
def generate_explanation(recommendation, factors):
    """
    Generate simple, regional-language-friendly explanation
    """
    explanation_parts = []
    
    # Primary reason
    if factors['festival_upcoming']:
        explanation_parts.append(
            f"{factors['festival_name']} is coming in {factors['days_until']} days"
        )
    
    if factors['weather_impact']:
        explanation_parts.append(
            f"Weather forecast shows {factors['weather_condition']}"
        )
    
    if factors['trend']:
        explanation_parts.append(
            f"Sales have been {factors['trend_direction']} by {factors['trend_pct']}%"
        )
    
    # Historical accuracy
    if factors['past_accuracy']:
        explanation_parts.append(
            f"Similar recommendations were {factors['accuracy_pct']}% accurate"
        )
    
    return " | ".join(explanation_parts)
```

## Data Models

### Core Data Entities

**Shop Profile**
```typescript
interface ShopProfile {
  shop_id: string;
  owner_name: string;
  shop_name: string;
  location: {
    latitude: number;
    longitude: number;
    address: string;
    pincode: string;
  };
  primary_categories: string[];
  preferred_language: string;
  created_at: Date;
  onboarding_completed: boolean;
}
```

**Product (SKU)**
```typescript
interface Product {
  sku_id: string;
  shop_id: string;
  product_name: string;
  category: string;
  subcategory: string;
  unit: string; // kg, liter, piece, etc.
  current_price: number;
  cost_price: number;
  barcode?: string;
  expiry_tracking: boolean;
  created_at: Date;
}
```

**Inventory**
```typescript
interface Inventory {
  inventory_id: string;
  shop_id: string;
  sku_id: string;
  quantity: number;
  last_updated: Date;
  reorder_threshold: number;
  last_restock_date: Date;
  expiry_date?: Date;
}
```

**Sales Transaction**
```typescript
interface SalesTransaction {
  transaction_id: string;
  shop_id: string;
  sku_id: string;
  quantity: number;
  unit_price: number;
  total_amount: number;
  timestamp: Date;
  payment_method: string;
  synced: boolean;
}
```

**Recommendation**
```typescript
interface Recommendation {
  recommendation_id: string;
  shop_id: string;
  sku_id: string;
  type: 'stocking' | 'pricing' | 'discount';
  suggested_quantity?: number;
  suggested_price?: number;
  current_value: number;
  confidence_score: number;
  explanation: string;
  factors: {
    festival?: string;
    weather?: string;
    trend?: string;
    historical_accuracy?: number;
  };
  generated_at: Date;
  expires_at: Date;
  status: 'pending' | 'accepted' | 'rejected' | 'expired';
  user_feedback?: string;
}
```

**Forecast**
```typescript
interface DemandForecast {
  forecast_id: string;
  shop_id: string;
  sku_id: string;
  forecast_date: Date;
  predicted_demand: number;
  confidence_interval_lower: number;
  confidence_interval_upper: number;
  model_version: string;
  generated_at: Date;
}
```

**Alert**
```typescript
interface Alert {
  alert_id: string;
  shop_id: string;
  sku_id?: string;
  type: 'low_stock' | 'overstock' | 'fast_moving' | 'dead_stock' | 'festival_reminder';
  severity: 'low' | 'medium' | 'high';
  message: string;
  created_at: Date;
  read: boolean;
  action_taken: boolean;
}
```

### Database Schema Design

**PostgreSQL Tables:**

```sql
-- Shops table
CREATE TABLE shops (
  shop_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_name VARCHAR(255) NOT NULL,
  shop_name VARCHAR(255) NOT NULL,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  address TEXT,
  pincode VARCHAR(10),
  primary_categories TEXT[],
  preferred_language VARCHAR(10),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  onboarding_completed BOOLEAN DEFAULT FALSE
);

-- Products table
CREATE TABLE products (
  sku_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(shop_id) ON DELETE CASCADE,
  product_name VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  subcategory VARCHAR(100),
  unit VARCHAR(20),
  current_price DECIMAL(10, 2),
  cost_price DECIMAL(10, 2),
  barcode VARCHAR(50),
  expiry_tracking BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(shop_id, product_name, unit)
);

-- Inventory table
CREATE TABLE inventory (
  inventory_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(shop_id) ON DELETE CASCADE,
  sku_id UUID REFERENCES products(sku_id) ON DELETE CASCADE,
  quantity DECIMAL(10, 2) NOT NULL,
  last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  reorder_threshold DECIMAL(10, 2),
  last_restock_date DATE,
  expiry_date DATE,
  UNIQUE(shop_id, sku_id)
);

-- Sales transactions table (partitioned by date for performance)
CREATE TABLE sales_transactions (
  transaction_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(shop_id) ON DELETE CASCADE,
  sku_id UUID REFERENCES products(sku_id) ON DELETE SET NULL,
  quantity DECIMAL(10, 2) NOT NULL,
  unit_price DECIMAL(10, 2) NOT NULL,
  total_amount DECIMAL(10, 2) NOT NULL,
  timestamp TIMESTAMP NOT NULL,
  payment_method VARCHAR(50),
  synced BOOLEAN DEFAULT TRUE
) PARTITION BY RANGE (timestamp);

-- Recommendations table
CREATE TABLE recommendations (
  recommendation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(shop_id) ON DELETE CASCADE,
  sku_id UUID REFERENCES products(sku_id) ON DELETE CASCADE,
  type VARCHAR(20) NOT NULL,
  suggested_quantity DECIMAL(10, 2),
  suggested_price DECIMAL(10, 2),
  current_value DECIMAL(10, 2),
  confidence_score DECIMAL(3, 2),
  explanation TEXT,
  factors JSONB,
  generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  status VARCHAR(20) DEFAULT 'pending',
  user_feedback TEXT
);

-- Forecasts table
CREATE TABLE demand_forecasts (
  forecast_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(shop_id) ON DELETE CASCADE,
  sku_id UUID REFERENCES products(sku_id) ON DELETE CASCADE,
  forecast_date DATE NOT NULL,
  predicted_demand DECIMAL(10, 2) NOT NULL,
  confidence_interval_lower DECIMAL(10, 2),
  confidence_interval_upper DECIMAL(10, 2),
  model_version VARCHAR(50),
  generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(shop_id, sku_id, forecast_date)
);

-- Alerts table
CREATE TABLE alerts (
  alert_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  shop_id UUID REFERENCES shops(shop_id) ON DELETE CASCADE,
  sku_id UUID REFERENCES products(sku_id) ON DELETE SET NULL,
  type VARCHAR(50) NOT NULL,
  severity VARCHAR(10) NOT NULL,
  message TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  read BOOLEAN DEFAULT FALSE,
  action_taken BOOLEAN DEFAULT FALSE
);

-- Indexes for performance
CREATE INDEX idx_sales_shop_timestamp ON sales_transactions(shop_id, timestamp DESC);
CREATE INDEX idx_inventory_shop ON inventory(shop_id);
CREATE INDEX idx_recommendations_shop_status ON recommendations(shop_id, status);
CREATE INDEX idx_forecasts_shop_date ON demand_forecasts(shop_id, forecast_date);
CREATE INDEX idx_alerts_shop_read ON alerts(shop_id, read);
```

**SQLite Schema (Mobile App):**

The mobile app maintains a simplified schema for offline operation:

```sql
-- Local sales transactions (pending sync)
CREATE TABLE local_sales (
  local_id INTEGER PRIMARY KEY AUTOINCREMENT,
  sku_id TEXT NOT NULL,
  quantity REAL NOT NULL,
  unit_price REAL NOT NULL,
  total_amount REAL NOT NULL,
  timestamp INTEGER NOT NULL,
  synced INTEGER DEFAULT 0
);

-- Cached inventory
CREATE TABLE cached_inventory (
  sku_id TEXT PRIMARY KEY,
  product_name TEXT NOT NULL,
  quantity REAL NOT NULL,
  last_updated INTEGER NOT NULL
);

-- Cached recommendations
CREATE TABLE cached_recommendations (
  recommendation_id TEXT PRIMARY KEY,
  sku_id TEXT NOT NULL,
  type TEXT NOT NULL,
  suggested_quantity REAL,
  suggested_price REAL,
  explanation TEXT,
  generated_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL
);
```

## Voice Assistant Design

### Speech-to-Text Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant STT as Speech-to-Text API
    participant NLU as Intent Recognition
    participant Backend
    
    User->>App: Press mic button
    App->>User: Show listening indicator
    User->>App: Speak command
    App->>STT: Send audio stream
    STT->>App: Return transcribed text
    App->>NLU: Parse intent and entities
    NLU->>App: Return structured command
    App->>Backend: Execute action
    Backend->>App: Return result
    App->>User: Display and speak response
```

### Supported Regional Languages

1. **Hindi** (हिन्दी)
2. **Tamil** (தமிழ்)
3. **Telugu** (తెలుగు)
4. **Marathi** (मराठी)
5. **Bengali** (বাংলা)
6. **Gujarati** (ગુજરાતી)
7. **Kannada** (ಕನ್ನಡ)
8. **Malayalam** (മലയാളം)

### Intent Recognition

The system recognizes the following intents:

```typescript
enum VoiceIntent {
  RECORD_SALE = 'record_sale',
  CHECK_STOCK = 'check_stock',
  GET_RECOMMENDATIONS = 'get_recommendations',
  VIEW_INSIGHTS = 'view_insights',
  SET_ALERT = 'set_alert',
  UNKNOWN = 'unknown'
}

interface ParsedIntent {
  intent: VoiceIntent;
  entities: {
    product_name?: string;
    quantity?: number;
    price?: number;
    date?: Date;
  };
  confidence: number;
}
```

### Example Voice Interactions

**Hindi Example - Recording a Sale:**
```
User: "आज सुबह 5 किलो चावल 50 रुपये किलो में बेचा"
(Aaj subah 5 kilo chawal 50 rupaye kilo mein becha)
Translation: "Sold 5 kg rice at 50 rupees per kg this morning"

System recognizes:
- Intent: RECORD_SALE
- Product: चावल (rice)
- Quantity: 5 kg
- Price: 50 rupees/kg

System responds: "ठीक है, 5 किलो चावल का बिक्री दर्ज कर दिया गया है"
(Theek hai, 5 kilo chawal ka bikri darj kar diya gaya hai)
Translation: "Okay, sale of 5 kg rice has been recorded"
```

**Tamil Example - Checking Stock:**
```
User: "எண்ணெய் எவ்வளவு இருக்கு?"
(Ennai evvalavu irukku?)
Translation: "How much oil is there?"

System recognizes:
- Intent: CHECK_STOCK
- Product: எண்ணெய் (oil)

System responds: "உங்கள் கடையில் 15 லிட்டர் எண்ணெய் உள்ளது"
(Ungal kadaiyil 15 litre ennai ulladhu)
Translation: "Your shop has 15 liters of oil"
```

**Telugu Example - Getting Recommendations:**
```
User: "రేపటికి ఏమి స్టాక్ చేయాలి?"
(Repatiki emi stock cheyali?)
Translation: "What should I stock for tomorrow?"

System recognizes:
- Intent: GET_RECOMMENDATIONS

System responds: "రేపు పండుగ కావడంతో పాలు, పండ్లు, మిఠాయిలు ఎక్కువగా స్టాక్ చేయండి"
(Repu panduga kavadanto palu, pandlu, mithailu ekkuvaga stock cheyandi)
Translation: "Since tomorrow is a festival, stock more milk, fruits, and sweets"
```

### Text-to-Speech Configuration

```typescript
interface TTSConfig {
  language: string;
  voice: 'male' | 'female';
  speed: number; // 0.8 to 1.2
  pitch: number; // 0.8 to 1.2
}

// Default configurations for regional languages
const ttsDefaults: Record<string, TTSConfig> = {
  'hi': { language: 'hi-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'ta': { language: 'ta-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'te': { language: 'te-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'mr': { language: 'mr-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'bn': { language: 'bn-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'gu': { language: 'gu-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'kn': { language: 'kn-IN', voice: 'female', speed: 0.9, pitch: 1.0 },
  'ml': { language: 'ml-IN', voice: 'female', speed: 0.9, pitch: 1.0 }
};
```

## Application Flow

### Primary User Flows

**1. Daily Morning Routine:**
```
Shop Owner opens app → 
Dashboard shows daily summary → 
Voice greeting: "Good morning! Here are today's recommendations" →
Top 3 stocking alerts displayed →
Owner reviews and accepts/rejects →
System updates inventory planning
```

**2. Recording a Sale:**
```
Owner presses mic button →
Speaks: "Sold 2 kg sugar at 45 rupees" →
System confirms: "Recorded 2 kg sugar sale" →
Inventory automatically updated →
If stock low, immediate alert shown
```

**3. Weekly Review:**
```
Owner navigates to Insights →
System shows weekly performance chart →
Highlights: "Sales up 12% this week" →
Shows top 5 and bottom 5 products →
Provides actionable recommendations
```

**4. Offline Operation:**
```
Internet connection lost →
App shows offline indicator →
Owner continues recording sales locally →
Sales stored in local SQLite →
Connection restored →
Background sync uploads all pending data →
Notification: "All data synced successfully"
```

### Data Synchronization Strategy

**Sync Priority Levels:**
1. **Critical (immediate)**: Sales transactions, inventory adjustments
2. **High (within 1 hour)**: Recommendation feedback, alert acknowledgments
3. **Medium (within 6 hours)**: Insights views, app usage analytics
4. **Low (daily)**: Settings changes, profile updates

**Conflict Resolution:**
- Sales data: Local device data always wins (source of truth)
- Inventory: Most recent timestamp wins
- Recommendations: Server data wins (always use latest AI output)
- Settings: Most recent change wins

**Sync Algorithm:**
```typescript
async function syncData() {
  // 1. Check connectivity
  if (!isOnline()) return;
  
  // 2. Upload local changes (critical first)
  const pendingSales = await getUnsyncedSales();
  if (pendingSales.length > 0) {
    await uploadSales(pendingSales);
    await markSalesSynced(pendingSales);
  }
  
  // 3. Download server updates
  const lastSyncTime = await getLastSyncTimestamp();
  const updates = await fetchUpdates(lastSyncTime);
  
  // 4. Apply updates to local DB
  await applyInventoryUpdates(updates.inventory);
  await cacheRecommendations(updates.recommendations);
  await cacheInsights(updates.insights);
  
  // 5. Update sync timestamp
  await setLastSyncTimestamp(Date.now());
}
```

## External Data Integration

### Weather API Integration

**Provider**: OpenWeatherMap API (or similar)

**Data Retrieved:**
- Current temperature
- Rainfall forecast (next 7 days)
- Humidity levels
- Extreme weather alerts

**Impact on Demand:**
```typescript
interface WeatherImpact {
  product_category: string;
  weather_condition: string;
  demand_multiplier: number;
}

const weatherImpactRules: WeatherImpact[] = [
  { product_category: 'cold_drinks', weather_condition: 'hot', demand_multiplier: 1.5 },
  { product_category: 'tea_coffee', weather_condition: 'cold', demand_multiplier: 1.3 },
  { product_category: 'umbrellas', weather_condition: 'rain', demand_multiplier: 2.0 },
  { product_category: 'ice_cream', weather_condition: 'hot', demand_multiplier: 1.8 }
];
```

### Festival Calendar Integration

**Data Source**: Static database with annual updates

**Festival Categories:**
- National festivals (Diwali, Holi, Eid, Christmas, etc.)
- Regional festivals (Pongal, Onam, Durga Puja, etc.)
- Local events (manually added by shop owner)

**Festival Impact Model:**
```typescript
interface FestivalImpact {
  festival_name: string;
  affected_categories: string[];
  demand_increase_pct: number;
  preparation_days: number;
}

const festivalImpacts: FestivalImpact[] = [
  {
    festival_name: 'Diwali',
    affected_categories: ['sweets', 'dry_fruits', 'oil', 'decorations'],
    demand_increase_pct: 200,
    preparation_days: 7
  },
  {
    festival_name: 'Eid',
    affected_categories: ['meat', 'dates', 'milk', 'vermicelli'],
    demand_increase_pct: 150,
    preparation_days: 5
  }
];
```

### Distributor API Integration (Optional)

**Integration Pattern**: REST API with OAuth 2.0 authentication

**Data Exchange:**
```typescript
// Request: Get product catalog
GET /api/distributor/catalog?category=groceries

// Response
{
  products: [
    {
      distributor_sku: "DIST-12345",
      product_name: "Tata Salt 1kg",
      wholesale_price: 18.50,
      mrp: 22.00,
      available_quantity: 500,
      minimum_order_quantity: 10,
      delivery_days: 2
    }
  ]
}

// Request: Place order
POST /api/distributor/orders
{
  shop_id: "uuid",
  items: [
    { distributor_sku: "DIST-12345", quantity: 20 }
  ],
  delivery_address: "...",
  payment_method: "cod"
}
```



## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, several redundancies were identified:
- Requirements 1.6 and 2.2 both test inventory decrement on sales (combined into Property 1)
- Requirements 3.3, 3.4, and 9.4, 9.5 all test external factor impact on forecasts (combined into Property 7)
- Multiple language localization requirements (1.5, 2.6, 4.6, 7.6) test the same behavior (combined into Property 24)
- Requirements 4.7 and 12.1 both test explanation inclusion (combined into Property 13)

### Core Data Integrity Properties

**Property 1: Sales recording updates inventory**
*For any* valid sales transaction with SKU, quantity, price, and timestamp, recording the sale should decrease the inventory for that SKU by exactly the sold quantity.
**Validates: Requirements 1.1, 1.6, 2.2**

**Property 2: CSV import round-trip consistency**
*For any* set of valid sales transactions, exporting to CSV then importing should produce equivalent sales records with all fields preserved.
**Validates: Requirements 1.2**

**Property 3: Invalid sales data rejection**
*For any* sales entry with missing required fields (SKU, quantity, price, or timestamp) or invalid values (negative quantity, negative price), the system should reject the entry and leave the database unchanged.
**Validates: Requirements 1.4**

**Property 4: Inventory addition increases stock**
*For any* SKU and positive quantity, adding stock should increase the inventory level by exactly the added quantity.
**Validates: Requirements 2.3**

**Property 5: Manual adjustments preserve reason**
*For any* inventory adjustment with a reason, both the quantity change and the reason text should be stored and retrievable.
**Validates: Requirements 2.5**

### Forecasting Properties

**Property 6: Forecasts generated for all active SKUs**
*For any* shop with at least 14 days of sales history, the AI engine should generate demand forecasts for all SKUs that have had at least one sale in the past 30 days.
**Validates: Requirements 3.1**

**Property 7: External factors influence forecasts**
*For any* product category affected by weather or festivals, when relevant external conditions occur (hot weather for cold drinks, upcoming Diwali for sweets), the forecast should be higher than the baseline forecast without those factors.
**Validates: Requirements 3.2, 3.3, 3.4, 9.4, 9.5**

**Property 8: Cold-start uses category benchmarks**
*For any* new shop with less than 14 days of sales data, forecasts should be based on category-level benchmarks rather than shop-specific patterns.
**Validates: Requirements 3.5**

**Property 9: Forecasts update with new data**
*For any* SKU, if new sales data is added, the next forecast generation should produce a different forecast value that incorporates the new information.
**Validates: Requirements 3.6**

**Property 10: Low confidence forecasts are flagged**
*For any* forecast with confidence score below 0.6, the system should include an uncertainty indicator in the recommendation.
**Validates: Requirements 3.7**

### Recommendation Properties

**Property 11: Recommendations include quantity**
*For any* stocking recommendation, the suggested order quantity should be a positive number.
**Validates: Requirements 4.2**

**Property 12: Recommendations consider current inventory**
*For any* SKU with current inventory level I and daily demand D, if I < 3*D, the recommendation should have higher priority than SKUs with I >= 3*D.
**Validates: Requirements 4.3, 4.4**

**Property 13: Recommendations include explanations**
*For any* recommendation, the explanation field should be non-empty and contain at least one factor (festival, weather, trend, or historical accuracy).
**Validates: Requirements 4.7, 12.1, 12.2**

### Pricing Properties

**Property 14: Discounts maintain positive margins**
*For any* pricing recommendation with a discount, the suggested price should be greater than the cost price (ensuring positive margin).
**Validates: Requirements 5.2**

**Property 15: Dead stock triggers discounts**
*For any* SKU with inventory age exceeding 30 days or days-of-supply exceeding 30, the system should generate a discount recommendation.
**Validates: Requirements 5.1**

**Property 16: Festival pricing adjustments**
*For any* product in a festival-affected category when a relevant festival is within 7 days, pricing recommendations should suggest maintaining or increasing prices rather than discounting.
**Validates: Requirements 5.5**

**Property 17: Currency formatting consistency**
*For any* price or amount displayed in the system, it should be formatted in Indian Rupees (₹) with two decimal places.
**Validates: Requirements 5.6**

### Voice Interaction Properties

**Property 18: Voice response language matches query language**
*For any* voice query in a supported regional language, the text-to-speech response should use the same language as the query.
**Validates: Requirements 6.3**

### Insights Properties

**Property 19: Daily summaries contain required elements**
*For any* daily summary, it should include total sales amount, list of top-selling items (at least top 3), and count of active alerts.
**Validates: Requirements 7.1**

**Property 20: Weekly summaries include comparisons**
*For any* weekly summary, it should include percentage change in sales compared to the previous week.
**Validates: Requirements 7.2**

**Property 21: Fast-moving items identification**
*For any* SKU with sales velocity in the top 20% of all SKUs, it should be flagged as a fast-moving item in insights.
**Validates: Requirements 7.3**

**Property 22: Dead stock identification**
*For any* SKU with zero sales in the past 7 days and non-zero inventory, it should be flagged as dead stock in insights.
**Validates: Requirements 7.4**

**Property 23: Inventory turnover calculation**
*For any* time period, inventory turnover should be calculated as (total sales value) / (average inventory value) and included in insights.
**Validates: Requirements 7.5**

### Localization Properties

**Property 24: Regional language support**
*For any* user interface element (recommendations, insights, alerts, inventory status), when the shop owner's preferred language is set to a supported regional language, all text should be displayed in that language.
**Validates: Requirements 1.5, 2.6, 4.6, 7.6**

### Alert Properties

**Property 25: Low stock alerts trigger correctly**
*For any* SKU where current inventory falls below the reorder threshold, a low stock alert should be generated.
**Validates: Requirements 8.1**

**Property 26: Overstock alerts trigger correctly**
*For any* SKU where days-of-supply exceeds 45 days, an overstock alert should be generated.
**Validates: Requirements 8.2**

**Property 27: Fast-moving item notifications**
*For any* SKU that transitions into the top 20% sales velocity, a fast-moving item notification should be generated.
**Validates: Requirements 8.3**

**Property 28: Dead stock alerts with time threshold**
*For any* SKU with zero sales for 7 consecutive days and non-zero inventory, a dead stock alert should be generated.
**Validates: Requirements 8.4**

**Property 29: Festival preparation reminders**
*For any* festival in the calendar that is exactly 5 days away, a preparation reminder should be generated.
**Validates: Requirements 8.5**

**Property 30: Alert preferences are respected**
*For any* alert type that a shop owner has disabled in preferences, no alerts of that type should be generated for that shop.
**Validates: Requirements 8.7**

### External Data Properties

**Property 31: Weather data location accuracy**
*For any* shop with location coordinates (latitude, longitude), weather data should be fetched for coordinates within 10km of the shop location.
**Validates: Requirements 9.1**

**Property 32: Custom events persistence**
*For any* local event added manually by a shop owner, the event should be stored and retrievable for future forecast calculations.
**Validates: Requirements 9.3**

### Offline Support Properties

**Property 33: Offline sales recording**
*For any* sales transaction entered while the device is offline, the transaction should be stored locally and marked as unsynced.
**Validates: Requirements 10.1**

**Property 34: Sync uploads offline data**
*For any* locally stored unsynced transactions, when connectivity is restored, all transactions should be uploaded to the backend and marked as synced.
**Validates: Requirements 10.2**

**Property 35: Recommendations cached for offline access**
*For any* set of recommendations generated while online, they should remain accessible in the mobile app when offline until they expire.
**Validates: Requirements 10.3**

**Property 36: Product catalog cached**
*For any* product in the shop's catalog, basic product information (name, category, unit) should be available offline.
**Validates: Requirements 10.4**

**Property 37: Sync conflict resolution prioritizes local sales**
*For any* sales transaction that exists both locally and on the server with different values, the local device version should be preserved as the source of truth.
**Validates: Requirements 10.6**

### Security Properties

**Property 38: Authentication required for data access**
*For any* API request to access sales data, inventory data, or recommendations, if the request lacks valid authentication credentials, it should be rejected with a 401 Unauthorized response.
**Validates: Requirements 11.1**

**Property 39: Logout clears sensitive data**
*For any* shop owner session, when logout is triggered, all cached sales data, inventory data, and recommendations should be removed from device memory.
**Validates: Requirements 11.5**

**Property 40: Session timeout enforcement**
*For any* authenticated session, if no user activity occurs for 30 minutes, the session should be automatically terminated and require re-authentication.
**Validates: Requirements 11.6**

### Explainability Properties

**Property 41: Historical accuracy tracking**
*For any* recommendation that was accepted by a shop owner, the system should track whether the actual outcome matched the prediction and calculate an accuracy percentage.
**Validates: Requirements 12.3**

**Property 42: Feedback submission and storage**
*For any* recommendation, shop owners should be able to submit feedback (positive, negative, or neutral) and that feedback should be stored with the recommendation ID.
**Validates: Requirements 12.4**

### Distributor Integration Properties

**Property 43: Distributor price display**
*For any* product available from integrated distributors, the current wholesale price from each distributor should be displayed alongside the product.
**Validates: Requirements 15.1**

**Property 44: Distributor availability status**
*For any* product from an integrated distributor, the availability status (in stock, out of stock, limited stock) should be displayed.
**Validates: Requirements 15.2**

**Property 45: Multi-distributor price comparison**
*For any* product available from multiple distributors, the system should display all prices sorted from lowest to highest.
**Validates: Requirements 15.4**

**Property 46: Order history persistence**
*For any* order placed through the system to a distributor, the order details (items, quantities, prices, timestamp) should be stored and retrievable in order history.
**Validates: Requirements 15.5**

**Property 47: Graceful degradation without distributor data**
*For any* system function (forecasting, recommendations, insights), if distributor APIs are unavailable, the function should continue operating using only local shop data.
**Validates: Requirements 15.6**

### CSV Import Properties

**Property 48: Inventory CSV import round-trip**
*For any* set of valid inventory records, exporting to CSV then importing should produce equivalent inventory data with all fields preserved.
**Validates: Requirements 14.4**

## Error Handling

### Error Categories

**1. Data Validation Errors**
- Invalid SKU references
- Negative quantities or prices
- Missing required fields
- Invalid date formats
- Out-of-range values

**Error Response:**
```typescript
{
  error_code: "VALIDATION_ERROR",
  message: "User-friendly error message in regional language",
  field: "quantity",
  details: "Quantity must be a positive number"
}
```

**2. External Service Failures**
- Weather API unavailable
- Distributor API timeout
- Speech-to-text service error

**Handling Strategy:**
- Use cached data when available
- Degrade gracefully (continue with reduced functionality)
- Retry with exponential backoff (3 attempts)
- Log errors for monitoring
- Display user-friendly message

**3. Offline Operation Errors**
- Sync conflicts
- Local storage full
- Data corruption

**Handling Strategy:**
- Prioritize local sales data in conflicts
- Implement storage cleanup for old cached data
- Validate data integrity on sync
- Provide manual conflict resolution UI if needed

**4. Authentication Errors**
- Invalid PIN
- Session expired
- Account locked

**Handling Strategy:**
- Clear error messages without exposing security details
- Rate limiting on failed attempts (5 attempts, then 15-minute lockout)
- Automatic session refresh before expiry
- Secure session storage

**5. AI Model Errors**
- Insufficient data for forecast
- Model prediction failure
- Confidence below threshold

**Handling Strategy:**
- Fall back to category benchmarks
- Display uncertainty clearly to users
- Allow manual override of recommendations
- Log errors for model improvement

### Error Logging

All errors should be logged with:
- Timestamp
- Shop ID (anonymized in logs)
- Error type and code
- Stack trace (for system errors)
- User action that triggered error
- Device and app version information

### User-Facing Error Messages

Error messages should be:
- In the user's preferred regional language
- Simple and non-technical
- Actionable (suggest what user can do)
- Reassuring (data is safe, can try again)

**Example Error Messages:**

```typescript
const errorMessages = {
  'hi': {
    'INVALID_QUANTITY': 'कृपया सही मात्रा दर्ज करें',
    'NETWORK_ERROR': 'इंटरनेट कनेक्शन नहीं है। ऑफलाइन मोड में काम जारी रखें।',
    'SYNC_FAILED': 'डेटा सिंक नहीं हो सका। बाद में फिर से कोशिश करेंगे।'
  },
  'ta': {
    'INVALID_QUANTITY': 'சரியான அளவை உள்ளிடவும்',
    'NETWORK_ERROR': 'இணைய இணைப்பு இல்லை। ஆஃப்லைன் பயன்முறையில் தொடரவும்.',
    'SYNC_FAILED': 'தரவு ஒத்திசைக்க முடியவில்லை। பின்னர் மீண்டும் முயற்சிக்கவும்.'
  }
};
```

## Testing Strategy

### Dual Testing Approach

The AI Kirana Brain system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of sales recording, inventory updates
- Edge cases (zero inventory, expired products, first-time user)
- Error conditions (invalid input, network failures, authentication errors)
- Integration points (API endpoints, database operations, external service calls)
- UI component rendering and interaction

**Property-Based Tests** focus on:
- Universal properties that hold across all inputs (inventory invariants, pricing constraints)
- Data integrity across operations (round-trip consistency, sync correctness)
- Recommendation quality (all recommendations have explanations, prices maintain margins)
- Localization completeness (all UI elements translated)
- Security properties (authentication required, session timeouts)

### Property-Based Testing Configuration

**Framework Selection:**
- **JavaScript/TypeScript**: fast-check
- **Python**: Hypothesis
- **Kotlin/Android**: Kotest Property Testing

**Test Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tag format: `Feature: ai-kirana-brain, Property {N}: {property_text}`

**Example Property Test (TypeScript with fast-check):**

```typescript
import fc from 'fast-check';

// Feature: ai-kirana-brain, Property 1: Sales recording updates inventory
test('sales recording decreases inventory by sold quantity', () => {
  fc.assert(
    fc.property(
      fc.record({
        sku_id: fc.uuid(),
        initial_inventory: fc.integer({ min: 10, max: 1000 }),
        sale_quantity: fc.integer({ min: 1, max: 10 }),
        unit_price: fc.float({ min: 1, max: 1000 })
      }),
      async (data) => {
        // Setup: Create SKU with initial inventory
        await setInventory(data.sku_id, data.initial_inventory);
        
        // Action: Record sale
        await recordSale({
          sku_id: data.sku_id,
          quantity: data.sale_quantity,
          unit_price: data.unit_price,
          timestamp: new Date()
        });
        
        // Assert: Inventory decreased by exact amount
        const newInventory = await getInventory(data.sku_id);
        expect(newInventory).toBe(data.initial_inventory - data.sale_quantity);
      }
    ),
    { numRuns: 100 }
  );
});

// Feature: ai-kirana-brain, Property 14: Discounts maintain positive margins
test('discount recommendations maintain positive margins', () => {
  fc.assert(
    fc.property(
      fc.record({
        sku_id: fc.uuid(),
        cost_price: fc.float({ min: 10, max: 100 }),
        current_price: fc.float({ min: 15, max: 150 }),
        inventory_age: fc.integer({ min: 30, max: 90 })
      }),
      async (data) => {
        // Ensure current price > cost price
        fc.pre(data.current_price > data.cost_price);
        
        // Action: Generate pricing recommendation
        const recommendation = await generatePricingRecommendation({
          sku_id: data.sku_id,
          cost_price: data.cost_price,
          current_price: data.current_price,
          inventory_age: data.inventory_age
        });
        
        // Assert: Suggested price maintains positive margin
        if (recommendation.type === 'discount') {
          expect(recommendation.suggested_price).toBeGreaterThan(data.cost_price);
        }
      }
    ),
    { numRuns: 100 }
  );
});
```

**Example Property Test (Python with Hypothesis):**

```python
from hypothesis import given, strategies as st
import pytest

# Feature: ai-kirana-brain, Property 2: CSV import round-trip consistency
@given(st.lists(
    st.fixed_dictionaries({
        'sku_id': st.uuids(),
        'quantity': st.floats(min_value=0.1, max_value=1000),
        'unit_price': st.floats(min_value=0.1, max_value=10000),
        'timestamp': st.datetimes()
    }),
    min_size=1,
    max_size=50
))
def test_csv_import_export_round_trip(sales_data):
    """
    Feature: ai-kirana-brain, Property 2: CSV import round-trip consistency
    For any set of valid sales transactions, exporting to CSV then importing
    should produce equivalent sales records.
    """
    # Export to CSV
    csv_content = export_sales_to_csv(sales_data)
    
    # Import from CSV
    imported_data = import_sales_from_csv(csv_content)
    
    # Assert: Data is equivalent (allowing for float precision)
    assert len(imported_data) == len(sales_data)
    for original, imported in zip(sales_data, imported_data):
        assert str(original['sku_id']) == str(imported['sku_id'])
        assert abs(original['quantity'] - imported['quantity']) < 0.01
        assert abs(original['unit_price'] - imported['unit_price']) < 0.01
        assert original['timestamp'] == imported['timestamp']
```

### Unit Test Examples

**Example Unit Tests:**

```typescript
// Test specific example: recording a sale of 5kg rice
test('record sale of 5kg rice at 50 rupees per kg', async () => {
  const riceSkuId = 'rice-basmati-1kg';
  await setInventory(riceSkuId, 100);
  
  await recordSale({
    sku_id: riceSkuId,
    quantity: 5,
    unit_price: 50,
    timestamp: new Date('2024-01-15T10:30:00')
  });
  
  const inventory = await getInventory(riceSkuId);
  expect(inventory).toBe(95);
});

// Test edge case: inventory reaches exactly zero
test('inventory marked as out of stock when reaching zero', async () => {
  const skuId = 'test-product';
  await setInventory(skuId, 5);
  
  await recordSale({
    sku_id: skuId,
    quantity: 5,
    unit_price: 10,
    timestamp: new Date()
  });
  
  const status = await getInventoryStatus(skuId);
  expect(status).toBe('out_of_stock');
});

// Test error condition: negative quantity
test('reject sale with negative quantity', async () => {
  await expect(
    recordSale({
      sku_id: 'test-sku',
      quantity: -5,
      unit_price: 10,
      timestamp: new Date()
    })
  ).rejects.toThrow('Quantity must be positive');
});

// Test integration: festival calendar affects forecast
test('Diwali increases forecast for sweets category', async () => {
  const sweetSkuId = 'ladoo-1kg';
  
  // Set up: Add Diwali 5 days from now
  const diwaliDate = addDays(new Date(), 5);
  await addFestival({ name: 'Diwali', date: diwaliDate });
  
  // Generate forecast
  const forecast = await generateForecast(sweetSkuId, diwaliDate);
  const baselineForecast = await generateForecast(sweetSkuId, addDays(new Date(), 20));
  
  // Assert: Diwali forecast is higher
  expect(forecast.predicted_demand).toBeGreaterThan(baselineForecast.predicted_demand);
});
```

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 48 correctness properties implemented
- **Integration Test Coverage**: All API endpoints and external integrations
- **E2E Test Coverage**: Critical user flows (onboarding, sales recording, viewing recommendations)

### Testing in Different Environments

**Development:**
- Run all unit tests on every commit
- Run property tests on every pull request
- Mock external services (weather API, distributor APIs)

**Staging:**
- Run full test suite including integration tests
- Use test instances of external services
- Test with realistic data volumes

**Production:**
- Continuous monitoring of error rates
- A/B testing for ML model improvements
- Synthetic transaction testing for critical paths

## Security and Privacy

### Data Protection

**Encryption:**
- All data in transit encrypted with TLS 1.3
- All data at rest encrypted using AES-256
- Database encryption at column level for sensitive fields (sales amounts, inventory values)

**Access Control:**
- Shop owners can only access their own shop data
- Role-based access control (RBAC) for future multi-user support
- API rate limiting: 100 requests per minute per shop

**Data Minimization:**
- Collect only essential business data
- No personal customer data collected
- Anonymize data for analytics and model training

### Privacy Considerations

**User Consent:**
- Explicit consent required during onboarding
- Clear explanation of data usage
- Opt-in for sharing anonymized data to improve AI models

**Data Retention:**
- Sales data retained for 2 years
- Recommendations retained for 90 days
- Logs retained for 30 days
- User can request data deletion (GDPR-style right to be forgotten)

**Third-Party Sharing:**
- No individual shop data shared with third parties
- Aggregated, anonymized insights may be shared with distributors (with consent)
- External APIs (weather, speech) use minimal data necessary

### Compliance

**Indian Data Protection:**
- Compliance with Digital Personal Data Protection Act (DPDP)
- Data stored in Indian data centers
- Clear privacy policy in regional languages

## Limitations and Future Enhancements

### Current Limitations

**1. Data Requirements:**
- Requires minimum 14 days of sales history for accurate SKU-level forecasts
- Cold-start period has lower accuracy
- Limited effectiveness for shops with very few SKUs (<10 products)

**2. External Dependencies:**
- Requires internet connectivity for AI recommendations (cached offline)
- Weather API limited to major cities (may not cover very rural areas)
- Distributor integration depends on distributor API availability

**3. Language Support:**
- Voice recognition accuracy varies by language and accent
- Currently supports 8 Indian languages (many more exist)
- Technical terms may not translate well to all languages

**4. Device Requirements:**
- Android only (no iOS support)
- Requires minimum Android 5.0 (API 21)
- Voice features require Google Play Services

**5. AI Model Limitations:**
- Cannot predict truly unprecedented events
- Accuracy depends on data quality
- May not capture very local micro-trends

### Future Enhancements

**Phase 2 (3-6 months):**
- iOS app support
- Support for 5 additional Indian languages
- Integration with popular POS systems
- Automated reordering (with user approval)
- Competitor price tracking via crowdsourcing

**Phase 3 (6-12 months):**
- Multi-store support for shop owners with multiple locations
- Supplier relationship management
- Credit and payment tracking
- Customer loyalty program integration
- Advanced analytics dashboard

**Phase 4 (12+ months):**
- Computer vision for automated inventory counting
- Barcode scanning for faster data entry
- Predictive maintenance for refrigeration equipment
- Community features (shop owner network, best practices sharing)
- Integration with digital payment platforms

**AI Model Improvements:**
- Incorporate foot traffic data
- Social media trend analysis
- Hyperlocal event detection
- Collaborative filtering across similar shops
- Reinforcement learning from user feedback

### Scalability Considerations

**Current Design Supports:**
- Up to 100,000 shops
- Up to 1,000 SKUs per shop
- Up to 10,000 transactions per shop per month

**Scaling Strategy:**
- Horizontal scaling of backend services
- Database sharding by shop_id
- CDN for static assets and cached recommendations
- Async processing for ML model training
- Regional deployment for lower latency

### Success Metrics

**Primary Metrics:**
- Reduction in stockouts (target: 30% reduction in 3 months)
- Reduction in dead stock (target: 25% reduction in 3 months)
- Improvement in inventory turnover (target: 15% improvement in 3 months)
- User adoption rate (target: 60% of onboarded users active after 30 days)

**Secondary Metrics:**
- Recommendation acceptance rate (target: >50%)
- Voice interaction usage (target: >40% of users)
- Offline usage frequency (indicates reliability)
- Time saved per day (target: 30 minutes saved on inventory decisions)

**Business Impact:**
- Increase in profit margins (target: 5-10% improvement)
- Reduction in capital locked in inventory
- Improved cash flow
- Better customer satisfaction (fewer stockouts)
