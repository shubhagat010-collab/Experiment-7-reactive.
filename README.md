System.out.println("=== REACTIVE STREAMS OPERATORS DEMO ===\n");

// 1. MAP
demoMap();

// 2. FILTER
demoFilter();

// 3. FLATMAP
demoFlatMap();

// 4. REDUCE
demoReduce();

// 5. MERGE
demoMerge();

// 6. ZIP
demoZip();

// 7. CONCAT
demoConcat();

// Keep main thread alive for async demos
Thread.sleep(3000);
