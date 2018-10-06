In this article, we will learn how to update or modify existing XML file in Java using DOM Parser.

We will update the existing XML file with the following operations:

1. Add a new element
1. Update existing element attribute
1. Update existing element value
1. Delete existing element

Program Development Steps
1. Existing users.xml File
2. Program to Update Existing XML File using DOM Parser
3. Updated users.xml File

## 1. Existing users.xml File
Let’s say we have below source XML file. We will learn how to modify or edit this XML file in java program using DOM parser.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Users>
	<User>
		<id>1</id>
		<firstName>Ramesh</firstName>
		<lastName>Fadatare</lastName>
		<age>28</age>
		<gender>Male</gender>
	</User>
	<User>
		<id>2</id>
		<firstName>John</firstName>
		<lastName>Cena</lastName>
		<age>45</age>
		<gender>Male</gender>
	</User>
	<User>
		<id>3</id>
		<firstName>Tom</firstName>
		<lastName>Cruise</lastName>
		<age>40</age>
		<gender>Male</gender>
	</User>
</Users>
```

## 2. Program to Update Existing XML File using DOM Parser
Here is the java program that does all the above updates using DOM Parser.
```java
package net.javaguides.javaxmlparser.dom;

import java.io.File;
import java.io.IOException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.OutputKeys;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerConfigurationException;
import javax.xml.transform.TransformerException;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.TransformerFactoryConfigurationError;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;

import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

public class ModifyXMLFileInJava {
    public static void main(String[] args) {
        String filePath = "users.xml";
        File xmlFile = new File(filePath);
        DocumentBuilderFactory dbFactory = DocumentBuilderFactory.newInstance();
        DocumentBuilder dBuilder;
        try {
            dBuilder = dbFactory.newDocumentBuilder();

            // parse xml file and load into document
            Document doc = dBuilder.parse(xmlFile);

            doc.getDocumentElement().normalize();

            // update Element value
            updateElementValue(doc);

            // delete element
            deleteElement(doc);

            // add new element
            addElement(doc);

            // write the updated document to file or console
            writeXMLFile(doc);

        } catch (SAXException | ParserConfigurationException | IOException | TransformerException e1) {
            e1.printStackTrace();
        }
    }

    private static void writeXMLFile(Document doc)
    throws TransformerFactoryConfigurationError, TransformerConfigurationException, TransformerException {
        doc.getDocumentElement().normalize();
        TransformerFactory transformerFactory = TransformerFactory.newInstance();
        Transformer transformer = transformerFactory.newTransformer();
        DOMSource source = new DOMSource(doc);
        StreamResult result = new StreamResult(new File("users_updated.xml"));
        transformer.setOutputProperty(OutputKeys.INDENT, "yes");
        transformer.transform(source, result);
        System.out.println("XML file updated successfully");
    }

    /**
     * Add a new element salary to user element.
     * @param doc
     */
    private static void addElement(Document doc) {
        NodeList users = doc.getElementsByTagName("User");
        Element emp = null;

        // loop for each user
        for (int i = 0; i < users.getLength(); i++) {
            emp = (Element) users.item(i);
            Element salaryElement = doc.createElement("salary");
            salaryElement.appendChild(doc.createTextNode("10000"));
            emp.appendChild(salaryElement);
        }
    }

    /**
     * Delete gender element from User element
     * @param doc
     */
    private static void deleteElement(Document doc) {
        NodeList users = doc.getElementsByTagName("User");
        Element user = null;
        // loop for each user
        for (int i = 0; i < users.getLength(); i++) {
            user = (Element) users.item(i);
            Node genderNode = user.getElementsByTagName("gender").item(0);
            user.removeChild(genderNode);
        }

    }

    /**
     * Update firstName element value to Upper case.
     * @param doc
     */
    private static void updateElementValue(Document doc) {
        NodeList users = doc.getElementsByTagName("User");
        Element user = null;
        // loop for each user
        for (int i = 0; i < users.getLength(); i++) {
            user = (Element) users.item(i);
            Node name = user.getElementsByTagName("firstName").item(0).getFirstChild();
            name.setNodeValue(name.getNodeValue().toUpperCase());
        }
    }
}
```
## 3. Updated users.xml File
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<Users>
	<User>
		<id>1</id>
		<firstName>RAMESH</firstName>
		<lastName>Fadatare</lastName>
		<age>28</age>
		<salary>10000</salary>
	</User>
	<User>
		<id>2</id>
		<firstName>JOHN</firstName>
		<lastName>Cena</lastName>
		<age>45</age>
		<salary>10000</salary>
	</User>
	<User>
		<id>3</id>
		<firstName>TOM</firstName>
		<lastName>Cruise</lastName>
		<age>40</age>
		<salary>10000</salary>
	</User>
</Users>
```
Note that we have added new "salary" field to User tag, we have updated firstName from lower case to upper case and we deleted gender element from user tag.
