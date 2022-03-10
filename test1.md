# 测试页面

```
    private static void filterMap(){
        Map<String, Integer> map = new HashMap<>(3);
        map.put("zzs", 26);
        map.put("zli", 27);
        map.put("lww", 28);

        // 1. 过滤返回符合条件value集合
        List<Integer> zList = map.entrySet().stream().filter(r -> r.getKey().startsWith("z"))
                .map(r1 -> r1.getValue()).collect(Collectors.toList());
        System.out.println(JSONObject.toJSONString(zList));

        // 2. 过滤返回符合条件Map
        Map<String, Integer> zMapList = map.entrySet().stream().filter(r -> r.getKey().startsWith("z"))
                .collect(Collectors.toMap(p -> p.getKey(), p -> p.getValue()));
        System.out.println(JSONObject.toJSONString(zMapList));

    }
```