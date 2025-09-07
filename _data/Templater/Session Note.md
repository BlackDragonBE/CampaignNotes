<%*
// Get today's date in YYYY-MM-DD format
const today = tp.date.now("YYYY-MM-DD");

// Function to get the next session number
async function getNextSessionNumber() {
		try {
				// Get all files in the 1_SessionNotes folder
				const sessionFolder = app.vault.getAbstractFileByPath("1_SessionNotes");

        if (!sessionFolder || sessionFolder.children === undefined) {
            // If folder doesn't exist or can't be accessed, return null
            return null;
        }
        
        // Get all .md files that match the pattern number.md
        const sessionFiles = sessionFolder.children.filter(file => {
            return file.name.match(/^\d+\.md$/);
        });
        
        // Extract session numbers and find the highest one
        let maxSessionNumber = 0;
        for (const file of sessionFiles) {
            const match = file.name.match(/^(\d+)\.md$/);
            if (match) {
                const sessionNumber = parseInt(match[1]);
                if (sessionNumber > maxSessionNumber) {
                    maxSessionNumber = sessionNumber;
                }
            }
        }
        
        // Return the next session number
        return maxSessionNumber + 1;
    } catch (error) {
        console.error("Error getting next session number:", error);
        return null;
    }
}

// Get the next session number
const nextSessionNumber = await getNextSessionNumber();

// Generate filename and move file if we successfully got a session number
if (nextSessionNumber !== null) {
		const newFileName = `${nextSessionNumber}`;

    // Rename the current file
    await tp.file.rename(newFileName);
    
    // Move the file to the 1_SessionNotes folder
    await tp.file.move("1_SessionNotes/" + newFileName);
}
%>---
sessionDate: <% today %>
startLocation:
---

## Naam Locatie / Gebeurtenis

### Sub-sectie

- Notitie
- Notitie