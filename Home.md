<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ECE Student Contacts - 2025</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        #content { border: 1px solid #ccc; padding: 15px; margin-top: 10px; white-space: pre-line; }
        .menu { cursor: pointer; color: blue; text-decoration: underline; }
    </style>
</head>
<body>
    <h1>ECE Student Contacts - 2025</h1>
    <p>Select a semester:</p>
    <ul>
        <li class="menu" onclick="loadContent('sem2')">2nd Semester</li>
        <li class="menu" onclick="loadContent('sem4')">4th Semester</li>
        <li class="menu" onclick="loadContent('sem6')">6th Semester</li>
        <li class="menu" onclick="loadContent('sem8')">8th Semester</li>
        <li class="menu" onclick="loadContent('mtech')">M.TECH</li>
    </ul>
    <div id="content">Click on a semester to view student contacts.</div>
    
    <script>
        const studentContacts = {
            'sem2': `
            **Priyanka** - 6001600923
            **Subhasana** - 86388 58668
            **Sakil** - 93940 54410
            **Dhritiman** - 97066 56125
            **Madhusudan** - 8822394814
            **Bedanga** - 6002552720
            **Hirakjyoti** - 97065 49828
            **Rongsentoshi** - 87980 34945`,
            
            'sem4': `
            **Amiya** - 92336 62229
            **Charlie** - 81329 75442
            **Amin** - 78966 25390
            **Ankita** - 96785 46646
            **Bikram** - 93952 44898
            **Devraj** - 6900 691 204
            **Dhrubojyoti** - 70055 09639
            **Goodson** - 76359 49750
            **Rayel** - 8974352288
            **Rohit** - 97166 42488
            **Subham** - 70998 29406
            **Suvrojit** - 99575 52530
            **Yunyui** - 93654 56913
            **Kaushik** - 94353 07326
            **Swarnadip** - 9862654495`,
            
            'sem6': `
            **Bedanta** - 99542 50920
            **Lakhyajit** - 60030 83303`,
            
            'sem8': `
            **Papang** - 82589 76081
            **Kim** - 70059 70805
            **Issac** - 8415878195`,
            
            'mtech': `
            **Akashdeep** - 98548 30615`
        };

        function loadContent(sem) {
            document.getElementById('content').innerHTML = studentContacts[sem] || 'Content not found.';
        }
    </script>
</body>
</html>

