In this tutorial, we will learn how to convert Java objects from and to XML using Java Architecture for XML Binding (JAXB).

Java Architecture for XML Binding (JAXB) is a Java standard that defines how Java objects are converted from and to XML. It uses a standard set of mappings.

JAXB defines an API for reading and writing Java objects to and from XML documents.

Let's familiar with terms like Marshalling and Unmarshalling.
- JAXB Marshalling means Converting a Java Object to XML.

- JAXB Unmarshalling means Converting XML to Java Object.

Two important JAXB classes are:
- Unmarshaller is used to convert XML to Java Object.

- JAXBContext is the entry point for JAXB and provides methods to get marshaller and unmarshalled object.

: JAXB 2.0 provides support to annotation so less coding is required to develop JAXB application. The javax.xml.bind.annotation package provides classes and interfaces for JAXB 2.0.
ome basic and useful JAXB annotations are:

@XmlRootElement: This is a must have annotation for the Object to be used in JAXB. It defines the root element for the XML content.
@XmlType: It maps the class to the XML schema type. We can use it for ordering the elements in the XML.
@XmlTransient: This will make sure that the Object property is not written to the XML.
@XmlAttribute: This will create the Object property as attribute.
@XmlElement(name = “abc”): This will create the element with name “abc”
