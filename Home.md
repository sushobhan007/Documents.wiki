public ArrayList<Document> processJsonV4(Object source) throws JSONException {
        ArrayList<Document> rootDoc = new ArrayList<>();
        if (source instanceof JSONObject) {
            JSONObject jsonObject = (JSONObject) source;
            Document document = new Document();
            if (jsonObject.has("component") && !"containers/EmptyContainer.vue".equals(jsonObject.getString("component"))) {
                for (Iterator keys = jsonObject.keys(); keys.hasNext(); ) {
                    String key = (String) keys.next();
                    Object value = jsonObject.get(key);
                    document.append(key, value);
                }

            } else {
                for (Iterator keys = jsonObject.keys(); keys.hasNext(); ) {
                    String key = (String) keys.next();
                    Object value = jsonObject.get(key);
                    processJsonV4(value);
                }
            }
            rootDoc.add(document);
        }
        KLogger.info("RootDoc: " + rootDoc);
        return rootDoc;
    }