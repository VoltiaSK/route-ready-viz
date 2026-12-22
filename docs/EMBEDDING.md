# Embedding and data format

Moved here from the old README on 2026-12-22. Start with the [README](../README.md).

## Embedding in Webflow

### Method 1: Web Component (Recommended)

1. After deployment, your Web Component will be available at:
   ```
   https://your-vercel-domain.com/fleet-visualization.js
   ```

2. In Webflow, add a new "Embed" element where you want the visualization
3. Insert this code:

   ```html
   <script type="module" src="https://your-vercel-domain.com/fleet-visualization.js"></script>
   <fleet-visualization style="width: 100%; height: 800px;"></fleet-visualization>
   ```

4. To use custom JSON data:

   ```html
   <script type="module" src="https://your-vercel-domain.com/fleet-visualization.js"></script>
   <fleet-visualization data-url="https://example.com/your-vehicle-data.json" style="width: 100%; height: 800px;"></fleet-visualization>
   ```

### Method 2: iframe Embed

If you prefer using an iframe:

```html
<iframe src="https://your-vercel-domain.com" width="100%" height="800" frameborder="0" scrolling="no"></iframe>
```

With custom data:

```html
<iframe src="https://your-vercel-domain.com?dataUrl=https://example.com/your-vehicle-data.json" width="100%" height="800" frameborder="0" scrolling="no"></iframe>
```

## JSON Data Format

Your data should follow this format:

```json
{
  "data": [
    {
      "depot": "SK",
      "lorry": "VAN-001",
      "average_distance": 142,
      "minimum_distance": 28,
      "maximum_distance": 376,
      "median_distance": 120,
      "min_95_perc": 30,
      "max_95_perc": 230,
      "average_highway_distance": 85,
      "median_highway": 72
    }
    // More vehicle entries...
  ]
}
```
