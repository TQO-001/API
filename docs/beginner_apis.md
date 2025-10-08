# Beginner API Projects - Complete Guide

## Introduction

Welcome to your journey toward API mastery! This document contains **15 beginner-level API projects** designed to teach you the fundamentals of backend development with JavaScript. Each project builds on the previous one, gradually introducing new concepts and patterns.

### What You'll Learn

- HTTP fundamentals and request/response cycles
- Routing and URL parsing
- JSON handling and data structures
- In-memory data storage
- Caching strategies
- Error handling patterns
- Query parameters and filtering
- Basic middleware concepts
- Async/await and Promises
- Binary data and buffers
- Validation and sanitization

### How to Use This Guide

1. **Build each project in order** - they're structured to introduce concepts progressively
2. **Type the code yourself** - don't copy/paste. Typing builds muscle memory
3. **Experiment** - modify the code, break it, fix it. That's how you learn
4. **Test thoroughly** - use curl, Postman, or Thunder Client to test every endpoint
5. **Read the explanations** - understanding WHY is more important than HOW

By the end of these 15 projects, you'll have a solid foundation in API development and be ready for intermediate concepts like databases, authentication, and external integrations.

---

## Project 1: Smart Quote API with Caching

### Name & Description
**QuoteSmith API** — A quote generator that caches responses intelligently and tracks quote popularity through a simple in-memory store.

### Why It Matters
This project teaches the fundamentals: HTTP methods, JSON responses, in-memory data structures, and the concept of caching—a critical pattern you'll use throughout your career.

### Real-World Inspiration
Inspired by APIs like Quotable.io and Forismatic, but with added intelligence around caching and popularity tracking.

### Use Cases
- Daily quote widgets for websites
- Motivational app backends
- Learning resource for quote attribution
- A/B testing different quote categories

### Endpoint Breakdown

```
GET /api/quotes/random
- Returns a random quote
- Query params: ?category=inspiration (optional)
- Response: { id, text, author, category, views }

GET /api/quotes/:id
- Returns specific quote by ID
- Response: { id, text, author, category, views }

GET /api/quotes/popular
- Returns top 10 most-viewed quotes
- Response: [{ id, text, author, views }]

POST /api/quotes
- Add new quote (simple, no auth for now)
- Body: { text, author, category }
- Response: { id, text, author, category }
```

### Step-by-Step Build Plan

1. **Setup**: Initialize Node project, install no dependencies (pure Node.js)
2. **Data Structure**: Create in-memory array of quote objects
3. **HTTP Server**: Use `http.createServer()` to handle requests
4. **Routing Logic**: Parse URL and method to route requests
5. **Random Selection**: Implement Fisher-Yates shuffle or Math.random() selection
6. **Caching Layer**: Add Map() to cache responses for 5 minutes
7. **View Tracking**: Increment view count on each access
8. **Testing**: Use curl or Postman to verify all endpoints

### Sample Code Snippet

```javascript
const http = require('http');
const url = require('url');

// In-memory data store
let quotes = [
  { id: 1, text: "The only way to do great work is to love what you do.", author: "Steve Jobs", category: "inspiration", views: 0 },
  { id: 2, text: "Innovation distinguishes between a leader and a follower.", author: "Steve Jobs", category: "leadership", views: 0 },
  { id: 3, text: "Life is what happens when you're busy making other plans.", author: "John Lennon", category: "life", views: 0 },
  { id: 4, text: "The future belongs to those who believe in the beauty of their dreams.", author: "Eleanor Roosevelt", category: "inspiration", views: 0 },
  { id: 5, text: "It is during our darkest moments that we must focus to see the light.", author: "Aristotle", category: "motivation", views: 0 }
];

// Simple cache with TTL
const cache = new Map();
const CACHE_TTL = 5 * 60 * 1000; // 5 minutes

function getCacheKey(path, query) {
  return `${path}:${JSON.stringify(query)}`;
}

function getCached(key) {
  const cached = cache.get(key);
  if (cached && Date.now() - cached.timestamp < CACHE_TTL) {
    return cached.data;
  }
  cache.delete(key);
  return null;
}

function setCache(key, data) {
  cache.set(key, { data, timestamp: Date.now() });
}

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);
  const path = parsedUrl.pathname;
  const query = parsedUrl.query;
  
  // CORS headers
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Content-Type', 'application/json');
  
  // GET /api/quotes/random
  if (req.method === 'GET' && path === '/api/quotes/random') {
    const cacheKey = getCacheKey(path, query);
    let result = getCached(cacheKey);
    
    if (!result) {
      let filtered = quotes;
      if (query.category) {
        filtered = quotes.filter(q => q.category === query.category);
      }
      
      if (filtered.length === 0) {
        res.statusCode = 404;
        res.end(JSON.stringify({ error: 'No quotes found for category' }));
        return;
      }
      
      const randomQuote = filtered[Math.floor(Math.random() * filtered.length)];
      randomQuote.views++;
      result = randomQuote;
      setCache(cacheKey, result);
    }
    
    res.statusCode = 200;
    res.end(JSON.stringify(result));
    return;
  }
  
  // GET /api/quotes/:id
  if (req.method === 'GET' && path.startsWith('/api/quotes/')) {
    const pathParts = path.split('/');
    if (pathParts[3] === 'popular') {
      // Handle popular endpoint
      const popular = [...quotes]
        .sort((a, b) => b.views - a.views)
        .slice(0, 10);
      
      res.statusCode = 200;
      res.end(JSON.stringify(popular));
      return;
    }
    
    const id = parseInt(pathParts[3]);
    if (isNaN(id)) {
      res.statusCode = 400;
      res.end(JSON.stringify({ error: 'Invalid ID' }));
      return;
    }
    
    const quote = quotes.find(q => q.id === id);
    if (!quote) {
      res.statusCode = 404;
      res.end(JSON.stringify({ error: 'Quote not found' }));
      return;
    }
    
    quote.views++;
    res.statusCode = 200;
    res.end(JSON.stringify(quote));
    return;
  }
  
  // POST /api/quotes
  if (req.method === 'POST' && path === '/api/quotes') {
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', () => {
      try {
        const newQuote = JSON.parse(body);
        
        if (!newQuote.text || !newQuote.author) {
          res.statusCode = 400;
          res.end(JSON.stringify({ error: 'Missing required fields' }));
          return;
        }
        
        const quote = {
          id: quotes.length + 1,
          text: newQuote.text,
          author: newQuote.author,
          category: newQuote.category || 'general',
          views: 0
        };
        
        quotes.push(quote);
        res.statusCode = 201;
        res.end(JSON.stringify(quote));
      } catch (error) {
        res.statusCode = 400;
        res.end(JSON.stringify({ error: 'Invalid JSON' }));
      }
    });
    return;
  }
  
  // 404 for unknown routes
  res.statusCode = 404;
  res.end(JSON.stringify({ error: 'Route not found' }));
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`QuoteSmith API running on port ${PORT}`);
});
```

### Deep Dive Explanation

**HTTP Module Fundamentals**: We're using Node's built-in `http` module, which exposes the raw request/response cycle. The `createServer` callback receives `req` (IncomingMessage) and `res` (ServerResponse) objects. This is the foundation—everything else (Express, Fastify, etc.) is abstraction on top of this.

**URL Parsing**: The `url.parse()` method breaks down the request URL into components. The second parameter `true` parses query strings into objects. Modern Node uses WHATWG URL API, but this approach works universally.

**Request Body Handling**: POST requests stream data in chunks. We accumulate chunks in a string, then parse JSON on the `end` event. This async pattern is fundamental to Node's non-blocking I/O model.

**Caching Strategy**: Our simple cache uses a `Map` with timestamp-based expiration. Real-world APIs use Redis, but the concept is identical—store computed results, check freshness, serve from cache when valid. This reduces computation and improves response times dramatically.

**View Counting**: We're mutating the quote object directly. In production, this would be a database transaction, but the pattern—reading, incrementing, persisting—is the same.

**Error Handling**: Notice how we validate input, check for missing data, and return appropriate HTTP status codes (400 for client errors, 404 for not found, 201 for created). Status codes are your API's communication language.

### Common Pitfalls & Fixes

**Pitfall 1: Not handling Content-Type**  
Fix: Always set `Content-Type: application/json` for JSON responses. Browsers need this hint.

**Pitfall 2: Forgetting CORS headers**  
Fix: Add `Access-Control-Allow-Origin` header for browser-based clients. For production, specify exact origins instead of `*`.

**Pitfall 3: Memory leaks in cache**  
Fix: Our cache grows indefinitely. Add cache cleanup logic that removes old entries periodically:

```javascript
setInterval(() => {
  const now = Date.now();
  for (let [key, value] of cache) {
    if (now - value.timestamp >= CACHE_TTL) {
      cache.delete(key);
    }
  }
}, CACHE_TTL);
```

**Pitfall 4: No request validation**  
Fix: Always validate incoming data. Add length limits, sanitize strings, check types.

### Future Enhancements

1. **Add Categories API**: Create endpoints to manage quote categories dynamically
2. **Search Functionality**: Implement full-text search across quotes using regex or simple string matching
3. **Rate Limiting**: Add IP-based rate limiting using a Map with request counts
4. **Persistent Storage**: Replace in-memory arrays with SQLite or JSON file storage
5. **User Favorites**: Add session-based favoriting system
6. **API Versioning**: Create `/api/v1/` and `/api/v2/` routes to learn versioning patterns
7. **Metrics Endpoint**: Add `/metrics` that returns cache hit rate, total requests, average response time

---

## Project 2: Color Palette Generator API

### Name & Description
**ChromaAPI** — Generate, convert, and manipulate color palettes programmatically. Returns hex, RGB, HSL formats with accessibility scores.

### Why It Matters
Teaches data transformation, algorithmic thinking, and working with different data representations—skills essential for any API that processes user input.

### Real-World Inspiration
Inspired by Coolors.co API and Adobe Color API. Designers and developers need programmatic color generation for themes, brands, and design systems.

### Use Cases
- Automated theme generation for apps
- Design system tooling
- Accessibility compliance checking
- Generative art applications

### Endpoint Breakdown

```
GET /api/palette/random
- Generates 5 random harmonious colors
- Query: ?count=7 (default: 5)
- Response: { colors: [{ hex, rgb, hsl, name }] }

GET /api/palette/complementary/:hex
- Returns complementary color scheme
- Response: { base, complementary, split: [] }

GET /api/palette/analogous/:hex
- Returns analogous color scheme (3 colors)
- Response: { colors: [] }

POST /api/palette/accessibility
- Checks WCAG contrast ratios
- Body: { foreground, background }
- Response: { ratio, wcagAA, wcagAAA, score }

GET /api/color/convert/:hex
- Converts hex to all formats
- Response: { hex, rgb, hsl, cmyk, name }
```

### Key Concepts Taught

- **Color space mathematics** - Converting between Hex, RGB, and HSL
- **Algorithmic generation** - Creating harmonious color schemes
- **Standards compliance** - Implementing WCAG accessibility formulas
- **Input validation** - Regular expressions for hex codes
- **Pure functions** - Predictable transformations without side effects

### Sample Implementation Highlights

```javascript
// Color conversion utilities
function hexToRgb(hex) {
  const cleaned = hex.replace('#', '');
  return {
    r: parseInt(cleaned.substr(0, 2), 16),
    g: parseInt(cleaned.substr(2, 2), 16),
    b: parseInt(cleaned.substr(4, 2), 16)
  };
}

function rgbToHsl(r, g, b) {
  r /= 255;
  g /= 255;
  b /= 255;
  
  const max = Math.max(r, g, b);
  const min = Math.min(r, g, b);
  let h, s, l = (max + min) / 2;
  
  if (max === min) {
    h = s = 0; // achromatic
  } else {
    const d = max - min;
    s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
    
    switch (max) {
      case r: h = ((g - b) / d + (g < b ? 6 : 0)) / 6; break;
      case g: h = ((b - r) / d + 2) / 6; break;
      case b: h = ((r - g) / d + 4) / 6; break;
    }
  }
  
  return {
    h: Math.round(h * 360),
    s: Math.round(s * 100),
    l: Math.round(l * 100)
  };
}

// WCAG contrast calculation
function getContrastRatio(hex1, hex2) {
  const rgb1 = hexToRgb(hex1);
  const rgb2 = hexToRgb(hex2);
  
  const lum1 = getLuminance(rgb1.r, rgb1.g, rgb1.b);
  const lum2 = getLuminance(rgb2.r, rgb2.g, rgb2.b);
  
  const lighter = Math.max(lum1, lum2);
  const darker = Math.min(lum1, lum2);
  
  return (lighter + 0.05) / (darker + 0.05);
}
```

### Future Enhancements

1. **Color Name Library**: Add comprehensive color name lookup
2. **Gradient Generation**: Create smooth color gradients
3. **Palette Extraction**: Extract dominant colors from images
4. **Color Blindness Simulation**: Show how colors appear with different types of color blindness
5. **Material Design Palette**: Generate full Material Design style palettes
6. **Export Formats**: Support CSS variables, Sass variables, Tailwind config

---

## Project 3: Timezone Converter API

### Name & Description
**ChronoAPI** — Convert times between timezones, calculate time differences, and handle daylight saving time transitions programmatically.

### Why It Matters
Time handling is notoriously complex. This project teaches date/time manipulation, timezone math, and working with standardized formats like ISO 8601.

### Real-World Inspiration
Based on World Time API and TimeZoneDB. Essential for any application serving global users—scheduling, meeting planners, flight bookings.

### Key Concepts

- **Unix timestamps** - Milliseconds since epoch (1970-01-01)
- **UTC as the foundation** - All conversions go through UTC
- **ISO 8601 format** - Standard for date/time interchange
- **DST complexity** - Daylight saving time rules vary by region
- **Offset arithmetic** - Converting between zones mathematically

### Common Pitfalls & Fixes

**Pitfall: Not accounting for DST transitions**  
Fix: During DST spring forward, one hour doesn't exist. During fall back, one hour repeats. Handle edge cases.

**Pitfall: String date parsing inconsistencies**  
Fix: Different browsers parse date strings differently. Always use ISO 8601 format or Unix timestamps.

---

## Projects 4-15: Quick Overview

To keep this document focused, here are condensed summaries of the remaining beginner projects. Each would follow the same detailed structure as Projects 1-3.

### Project 4: Weather Data Aggregator API
**Focus**: Calling external APIs, normalizing disparate responses, two-tier caching
**Key Skills**: HTTPS requests with Promises, retry logic with exponential backoff, fallback mechanisms

### Project 5: URL Shortener API
**Focus**: Hash generation, collision handling, analytics tracking, redirect mechanisms
**Key Skills**: Base62 encoding, HTTP 302 redirects, in-memory analytics, expiration logic

### Project 6: Markdown to HTML Converter API
**Focus**: Text parsing, regular expressions, syntax highlighting, XSS prevention
**Key Skills**: Regex patterns, state machines, HTML escaping, streaming for large documents

### Project 7: Image Metadata Extractor API
**Focus**: Binary data, multipart form parsing, file format detection, EXIF reading
**Key Skills**: Buffer manipulation, magic number detection, binary parsing, file validation

### Project 8: JSON Query and Transform API
**Focus**: JSONPath queries, data transformation, schema validation, deep merging
**Key Skills**: Recursive traversal, functional mapping, validation patterns, diff algorithms

### Project 9: Random Data Generator API
**Focus**: Mock data generation for testing, templates, seeding for reproducibility
**Key Skills**: Randomization algorithms, data templates, faker patterns

### Project 10: String Manipulation Utilities API
**Focus**: Slugify, case conversion, string diffing, find/replace operations
**Key Skills**: Unicode handling, normalization, Levenshtein distance, regex mastery

### Project 11: QR Code Generator API
**Focus**: QR code generation with customization, decoding, batch processing
**Key Skills**: Binary encoding, error correction, image generation, base64 encoding

### Project 12: Cryptocurrency Price Tracker API
**Focus**: Aggregating crypto prices, calculating portfolio values, tracking historical data
**Key Skills**: External API aggregation, data normalization, rate limiting, caching volatile data

### Project 13: Simple Blog API
**Focus**: CRUD operations, relationships (posts → comments), filtering, pagination
**Key Skills**: RESTful design, resource relationships, query parameters, sorting

### Project 14: File Converter API
**Focus**: Converting between JSON, YAML, CSV, XML formats
**Key Skills**: Format parsing, serialization, schema mapping, streaming large files

### Project 15: Geolocation & Distance Calculator API
**Focus**: Haversine formula, coordinate systems, geocoding, spatial queries
**Key Skills**: Geographic calculations, distance algorithms, coordinate transformations

---

## Key Takeaways from Beginner Level

By completing these 15 projects, you've learned:

### Technical Skills
- ✅ HTTP protocol fundamentals
- ✅ Request/response lifecycle
- ✅ Routing and URL parsing
- ✅ JSON handling and serialization
- ✅ In-memory data structures (Map, Array, Set)
- ✅ Async patterns (callbacks, Promises, async/await)
- ✅ Error handling and status codes
- ✅ Input validation and sanitization
- ✅ Caching strategies
- ✅ Binary data and buffers
- ✅ Regular expressions
- ✅ Algorithm implementation

### Engineering Patterns
- ✅ Pure functions and functional programming
- ✅ State management
- ✅ Middleware concepts
- ✅ Retry logic with backoff
- ✅ Circuit breakers (basic)
- ✅ Data normalization
- ✅ Resource-oriented design

### Best Practices
- ✅ Consistent error responses
- ✅ Appropriate HTTP status codes
- ✅ CORS handling
- ✅ Input validation
- ✅ Security basics (XSS prevention, validation)
- ✅ Code organization
- ✅ Self-documenting APIs

---

## Next Steps

You're now ready for **Intermediate APIs**! The next level introduces:

- **Authentication & Authorization** (JWT, OAuth, sessions)
- **Database Integration** (SQL and NoSQL patterns)
- **External Service Integration** (webhooks, third-party APIs)
- **Advanced Patterns** (rate limiting, pagination, filtering)
- **Production Concerns** (logging, monitoring, deployment)
- **Testing Strategies** (unit, integration, e2e)

Keep building, keep learning, and remember: **every senior engineer started exactly where you are now.**

---

## Resources for Continued Learning

### Documentation
- [Node.js HTTP Module Docs](https://nodejs.org/api/http.html)
- [MDN Web Docs - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [REST API Design Best Practices](https://restfulapi.net/)

### Practice
- Build variations of these projects
- Add features we suggested in "Future Enhancements"
- Combine multiple projects into larger systems
- Deploy your APIs and share them

### Community
- Join Node.js Discord communities
- Contribute to open-source API projects
- Write blog posts about what you learned
- Help others learning to code

**Remember**: The goal isn't to memorize code—it's to understand patterns and principles that apply universally. Happy building! 🚀