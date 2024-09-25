<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>

<h1>Wiki Guide: Using JX for JSON Filtering - From Legacy to Modern JavaScript</h1>

<h2>Overview:</h2>
<p>JX is a powerful JSON processor that allows users to filter, transform, and manipulate JSON data using JavaScript. Whether you're coming from a background using <code>jq</code> or you're new to processing JSON, JX is designed to accommodate multiple styles of JavaScript, all of which produce the same results, ensuring flexibility and ease of use.</p>

<p>In this guide, we'll walk you through four different JavaScript approaches, from a legacy-style loop to a concise modern one-liner. Each example performs the same task—filtering dragons from a "Metallic" family in a JSON array—showcasing how JX supports a wide range of programming styles. The key takeaway is that regardless of which style you choose, JX delivers consistent results.</p>

<h2>Why Use Different Styles?</h2>
<p>JavaScript has evolved over the years, and many developers have different comfort levels with its syntax. The four examples below highlight this evolution, allowing you to write filters in the style you are most familiar with. Whether you're transitioning from <code>jq</code>, handling legacy code, or writing modern JavaScript, JX ensures you get the same filtered data across different syntax.</p>

<h3>Example 1: Legacy JavaScript (for loop)</h3>

<pre><code>
// filter-1.js
{ 
    var r = []; 
    for(i = 0; i < x.dragons.length; i++) { 
        let dragon = x.dragons[i];
        if(dragon.family == 'Metallic') {
            r[r.length] = dragon; 
        } 
    } 
    return r; 
}
</code></pre>

<p>This example uses an explicit <code>for</code> loop to iterate over the array. It is similar to what you might have used in the 90s or early 2000s, where each element is manually indexed, making the logic clear but verbose.</p>

<h3>Example 2: <code>for...of</code> Loop</h3>

<pre><code>
// filter-2.js
{ 
    var r = []; 
    for(dragon of x.dragons) { 
        if(dragon.family === 'Metallic') {
            r.push(dragon); 
        } 
    } 
    return r; 
}
</code></pre>

<p>Here, we use <code>for...of</code>, which is a cleaner approach than managing indices manually. This style strikes a balance between explicit logic and more modern iteration, common in ES6+.</p>

<h3>Example 3: Using <code>Array.filter()</code></h3>

<pre><code>
// filter-3.js
{ 
    var r = x.dragons.filter((dragon) => { return dragon.family === "Metallic" });
    return r; 
}
</code></pre>

<p>This version introduces functional programming using <code>Array.filter()</code>, which streamlines the process by embedding the condition directly in the function. It is a good example for those comfortable with modern JavaScript and functional programming.</p>

<h3>Example 4: One-Liner Arrow Function</h3>

<pre><code>
// filter-4.js
x.dragons.filter(dragon => dragon.family === "Metallic");
</code></pre>

<p>This final example is a concise, one-line solution using modern arrow functions with an implicit return. It’s ideal for users who prefer minimalist, clean code and is especially useful for command-line execution.</p>

<h2>All Styles Work Equally with JX</h2>
<p>No matter which style you use—whether it's the verbose legacy loop or the modern one-liner—JX will return the same filtered results. This is particularly useful for users transitioning from tools like <code>jq</code> or those who are new to JSON processing and want to get started without worrying about JavaScript's ever-evolving syntax.</p>

<h2>Why Use <code>.js</code> Files for Filters?</h2>
<p>Rather than writing filters directly in the command line (where escaping characters can be a headache across different terminals like Windows Command Prompt, PowerShell, or Linux Bash), you can store your filters in <code>.js</code> files. This eliminates the need for dealing with terminal-specific quirks, making it easier to run your filters consistently across environments. For example, to run a filter, you simply:</p>

<pre><code>jx -f filter-4.js tests/data/dragons.json</code></pre>

<p>This command executes your one-line filter from a file, simplifying the process regardless of the terminal or operating system you're working with.</p>

<h2>Conclusion:</h2>
<p>JX empowers you to filter and manipulate JSON data using the style of JavaScript you’re most comfortable with, all while ensuring the same powerful results. Whether you're used to older syntax or you're adopting the latest ES6+ features, JX is versatile enough to handle it all. The simplicity of using <code>.js</code> files also ensures smooth operations across different environments.</p>

<p>With JX, the choice is yours: write filters in a way that fits your workflow and get consistent, reliable results every time.</p>

</body>
</html>
