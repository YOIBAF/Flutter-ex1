import 'package:flutter/material.dart';

class PackingHomePageEx1 extends StatefulWidget {
  const PackingHomePageEx1({super.key});

  @override
  State<PackingHomePageEx1> createState() => _PackingHomePageState();
}

class _PackingHomePageState extends State<PackingHomePageEx1> {
  List<Map<String, dynamic>> items = [
    {"name": "Toothbrush", "packed": false},
    {"name": "Clothes", "packed": false},
    {"name": "Shoes", "packed": false},
    {"name": "Phone Charger", "packed": false},
    {"name": "Water Bottle", "packed": false},
  ];

  int get packedCount => items.where((item) => item["packed"]).length;

  void toggleItem(int index) {
    setState(() {
      items[index]["packed"] = !items[index]["packed"];
    });
  }

  void showSummary() {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => SummaryPage(
          packed: packedCount,
          total: items.length,
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Packing Checklist"),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: ListView.builder(
        padding: const EdgeInsets.all(12),
        itemCount: items.length,
        itemBuilder: (context, index) {
          return CheckboxListTile(
            title: Text(items[index]["name"]),
            value: items[index]["packed"],
            onChanged: (_) => toggleItem(index),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: showSummary,
        child: const Icon(Icons.check),
      ),
    );
  }
}

class SummaryPage extends StatelessWidget {
  final int packed;
  final int total;

  const SummaryPage({super.key, required this.packed, required this.total});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Packing Summary"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text(
              "Packed Items:",
              style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
            ),
            Text(
              "$packed / $total",
              style: const TextStyle(fontSize: 30, color: Colors.deepPurple),
            ),
            const SizedBox(height: 20),
            ElevatedButton(
              onPressed: () => Navigator.pop(context),
              child: const Text("Back to Checklist"),
            ),
          ],
        ),
      ),
    );
  }
}
