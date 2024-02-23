<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Obex Data Fetching Example</title>
  <!-- Link to Stella CSS framework -->
  <link rel="stylesheet" href="https://unpkg.com/stella.css/dist/stella.min.css">
  <style>
    /* Custom CSS styles */
    body {
      margin: 20px;
    }
    pre {
      background-color: #f4f4f4;
      padding: 10px;
      border-radius: 5px;
      overflow-x: auto;
    }
  </style>
</head>
<body>

  <header class="header">
    <h1 class="header__title">Obex Data Fetching Example</h1>
  </header>

  <div class="container">
    <section class="section">
      <h2 class="section__title">Lua Example: Fetching Data from Obex</h2>
      <p class="section__description">This Lua example demonstrates how to fetch data from obex and use it in your Lua script.</p>

      <h3 class="section__subtitle">Usage:</h3>
      <ol class="section__list">
        <li>Define a function <code>obex_fetch()</code> to fetch data from obex.</li>
        <li>Call <code>obex_fetch()</code> to retrieve the data.</li>
        <li>Use the fetched data in your script.</li>
      </ol>

      <h3 class="section__subtitle">Example:</h3>
      <pre><code class="lua">
-- Function to fetch data from obex (replace this with your actual implementation)
local function obex_fetch()
    -- Implement your logic here to fetch data from obex
    -- For demonstration purposes, returning a sample table
    return {
        username = 'example_user',
        build = 'nightly',
        discord = 'example_discord#1234'
    }
end

-- Fetch data from obex or use default values
local obex_data = obex_fetch and obex_fetch() or {username = 'admin', build = 'nightly', discord = ''}

-- Extract username from obex data
local username = obex_data.username

-- Print fetched data
print("Fetched data:")
print("Username:", username)
print("Build:", obex_data.build)
print("Discord:", obex_data.discord)
      </code></pre>

      <p>Replace the <code>obex_fetch()</code> function with your actual implementation to fetch data from obex. Modify the default values or adjust the code as needed for your use case.</p>
    </section>
  </div>

</body>
</html>
