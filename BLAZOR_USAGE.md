# Using streamers.json in a Blazor Application

This file provides examples of how to use the `streamers.json` data in a Blazor application.

## Data Structure

The JSON file contains:
```json
{
  "version": "1.0",
  "generated": "2025-10-14",
  "source": "https://github.com/groversaurus/awesome-developer-streams-test",
  "streamers": [
    {
      "name": "Streamer Name",
      "topics": ["Technology 1", "Technology 2"],
      "streaming_platforms": [
        {
          "platform": "Twitch",
          "url": "https://twitch.tv/username"
        }
      ],
      "languages": ["English"],
      "links": {
        "twitter": "https://twitter.com/username",
        "github": "https://github.com/username"
      }
    }
  ]
}
```

## C# Model Classes for Blazor

```csharp
public class StreamersData
{
    public string Version { get; set; }
    public string Generated { get; set; }
    public string Source { get; set; }
    public List<Streamer> Streamers { get; set; }
}

public class Streamer
{
    public string Name { get; set; }
    public List<string> Topics { get; set; }
    public List<StreamingPlatform> StreamingPlatforms { get; set; }
    public List<string> Languages { get; set; }
    public Dictionary<string, string> Links { get; set; }
}

public class StreamingPlatform
{
    public string Platform { get; set; }
    public string Url { get; set; }
}
```

## Loading the Data in Blazor

```csharp
@page "/streamers"
@inject HttpClient Http
@using System.Text.Json

<h3>Developer Streamers</h3>

@if (streamersData == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <p>Total Streamers: @streamersData.Streamers.Count</p>
    
    <input @bind="searchText" @bind:event="oninput" placeholder="Search topics..." />
    
    @foreach (var streamer in FilteredStreamers)
    {
        <div class="streamer-card">
            <h4>@streamer.Name</h4>
            <p><strong>Topics:</strong> @string.Join(", ", streamer.Topics)</p>
            @if (streamer.StreamingPlatforms.Any())
            {
                <p><strong>Streaming on:</strong></p>
                <ul>
                    @foreach (var platform in streamer.StreamingPlatforms)
                    {
                        <li><a href="@platform.Url" target="_blank">@platform.Platform</a></li>
                    }
                </ul>
            }
            @if (streamer.Links.Any())
            {
                <p><strong>Links:</strong></p>
                <ul>
                    @foreach (var link in streamer.Links)
                    {
                        <li><a href="@link.Value" target="_blank">@link.Key</a></li>
                    }
                </ul>
            }
        </div>
    }
}

@code {
    private StreamersData streamersData;
    private string searchText = "";

    private IEnumerable<Streamer> FilteredStreamers => 
        string.IsNullOrWhiteSpace(searchText) 
            ? streamersData?.Streamers ?? Enumerable.Empty<Streamer>()
            : streamersData?.Streamers.Where(s => 
                s.Topics.Any(t => t.Contains(searchText, StringComparison.OrdinalIgnoreCase)) ||
                s.Name.Contains(searchText, StringComparison.OrdinalIgnoreCase)
              ) ?? Enumerable.Empty<Streamer>();

    protected override async Task OnInitializedAsync()
    {
        // Load from wwwroot/streamers.json or fetch from GitHub
        streamersData = await Http.GetFromJsonAsync<StreamersData>("streamers.json");
    }
}
```

## Filtering Examples

Filter by specific technology:
```csharp
var rustStreamers = streamersData.Streamers
    .Where(s => s.Topics.Any(t => t.Contains("Rust", StringComparison.OrdinalIgnoreCase)))
    .ToList();
```

Filter by platform:
```csharp
var twitchStreamers = streamersData.Streamers
    .Where(s => s.StreamingPlatforms.Any(p => p.Platform == "Twitch"))
    .ToList();
```

Filter by language:
```csharp
var englishStreamers = streamersData.Streamers
    .Where(s => s.Languages.Contains("English"))
    .ToList();
```

## Notes

- Place `streamers.json` in your Blazor app's `wwwroot` folder for local access
- Alternatively, fetch directly from the GitHub repository
- Use `System.Text.Json` for deserialization (recommended for Blazor)
- Consider caching the data to reduce load times
