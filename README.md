# json-widget
A simple JSON widget hosted on GitHub Pages
// Initial JSON structure
let dashboard = {
  categories: [
    {
      id: "cat-1",
      name: "CSPM Executive Dashboard",
      widgets: [
        { id: "w-1", name: "Widget 1", text: "Random text for Widget 1" },
        { id: "w-2", name: "Widget 2", text: "Another random text for Widget 2" }
      ]
    },
    {
      id: "cat-2",
      name: "IAM Security Dashboard",
      widgets: [
        { id: "w-3", name: "Widget 1", text: "Random text for IAM widget" }
      ]
    }
  ]
};

// Function to add a widget to a category
function addWidget(categoryId, widgetName, widgetText) {
  const category = dashboard.categories.find(cat => cat.id === categoryId);
  if (!category) {
    console.log("Category not found!");
    return;
  }
  
  const newWidget = {
    id: "w-" + (Date.now()), 
    name: widgetName,
    text: widgetText
  };

  category.widgets.push(newWidget);
  console.log(`Widget '${widgetName}' added to ${category.name}`);
}

function removeWidget(categoryId, widgetId) {
  const category = dashboard.categories.find(cat => cat.id === categoryId);
  if (!category) {
    console.log("Category not found!");
    return;
  }

  category.widgets = category.widgets.filter(widget => widget.id !== widgetId);
  console.log(`Widget with ID '${widgetId}' removed from ${category.name}`);
}

addWidget("cat-1", "Widget 3", "User entered widget text");
removeWidget("cat-1", "w-1");

console.log(JSON.stringify(dashboard, null, 2));
