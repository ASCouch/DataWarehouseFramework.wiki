# Building a Better ETL Framework
 This project is aimed at providing a Community SSIS ETL Framework which deals with the need to develop an ETL Framework from a different perspective to many other offerings. The theory is fairly generic and the source code is designed around a simplified system based on the need to understand the model as a generic approach and it is aimed at being easily consumable by the reader and simply extensible to more complex systems. However even the simplified model has some complexities designed to make the reader think about the complexities of building a DW.

# Formulate the ETL on the Processing and not a Master Program
The most common approach to building frameworks is the idea of having a master program which runs the ETL, but this approach runs into difficulties when you are sourcing data from multiple systems, and failures can occur in any one of the source systems. So this framework seeks to aim for each ETL system to secure its data without suffering from an ETL failure in another source system. This is the great strength of the approach, which is very object focused.

# Break the ETL Problem down into Sequenced Steps
Having worked on developing a number of ETL systems, one of the biggest development challenges is the time wasted on resolving a very small issue in a specific processing sequence, when a large number of other sequences need to first be executed. If you formulate your design around making the ETL being event driven, where when a step fails the ETL just re-tries that single step you will quickly appreciate the benefits of making your ETL object or Sequence focused.

# Formulate your ETL Layers and Build Robust Storage
 At the heart of building an ETL into a Data Warehouse (DW) is to preserver the historical data as close to the source as possible, and then subsequently derive and transform the data for later consumption. Allowing each separate systems ETL to move the data into a sustained historical layer in the DW independently is a feature of the framework.

 We think of ETL as best being described by three fundamental layers:-
Staging where the basic need is to ingest the data 
Enterprise, where we seek to accumulate the data 
Transformation, where we make the data consumable in Data Marts, cubes and ready for Data Mining 

#  Articles Describing the ETL Model

To document this approach to ET I have written a series of articles:-

This article explains the theory behind the approach:-

http://www.ascassociates.biz/SSISPart1.aspx

This second article describes the staging of data:-

http://www.ascassociates.biz/SSISPart2.aspx

The third article describes the enterprise layer:-

http://www.ascassociates.biz/SSISPart3.aspx

The fourth article describes the transformation layer to a cube:-

 http://www.ascassociates.biz/SSISPart4.aspx

