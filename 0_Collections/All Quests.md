---
obsidianUIMode: preview
---
```dataviewjs
// Get all files from 7_Quests folder
let pages = dv.pages('"7_Quests"');

// Group pages by status (extracted from folder path)
let grouped = {};
for (let page of pages) {
    let status = page.file.folder.replace(/.*\/([^\/]+)$/, "$1");
    if (!grouped[status]) {
        grouped[status] = [];
    }
    grouped[status].push(page);
}

// Sort status keys
let sortedStatuses = Object.keys(grouped).sort();

// Create the grouped display
for (let status of sortedStatuses) {
    dv.header(3, status);
    let questList = grouped[status].map(page => page.file.link);
    dv.list(questList);
}
```