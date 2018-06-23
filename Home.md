Welcome to the US_Complaints wiki!
CAPSTONE PROJECT 1 PROPOSAL

PROBLEM STATEMENT:
Consumers, these days have become very selective and picky when it comes to selecting a bank and its services. Consumers expect smooth and hassle free transactions. Thus, while selecting or migrating from one bank to the other, consumers often heavily depend on positive word-of-mouth or online reviews to evaluate the bank services. I thus propose to investigate the United States Consumer Complaint Database and perform machine learning algorithms on the dataset to predict whether consumers were satisfied or disputed after registering complaints regarding specific services of banks all over the United States. 
STAKEHOLDERS:
Consumers will be interested in this solution while selecting or giving a thought of changing their bank. Additionally, banking companies need to know what their consumers think about them in order to improve their services. Also, companies will be able to track loopholes, for example, find out why a particular area has a lot of credit card fraud detections. The companies will aim at focusing on these complaints, their solutions thus retaining customers and maximizing profits. 
DATASET:
The dataset I will be working on is regarding Financial Services United States Consumer Complaint data available at data.gov and Kaggle in the form of comma separated values file format The data consist of 1,048, 575 instances with 18 attributes. 
DATA DESCRIPTION:
No.	Attribute	Type	Description
01	Date received	Datetime	The date when the complaint was received.
02	product	Categorical/string	The products regarding which the users got a complaint with. They are either mortgage, credit reporting, consumer loan, credit card, debt collection, student loan, or bank account service.

03	Sub product	String	Consumer specifies – example – if consumer loan is the product, vehicle loan is the specification given by the consumer 
04	Issue	String	
05	Sub-Issue	String	
06	Consumer complaint Narrative 	String	Complaint explained in detail 
07	Company Response	String	The initial reply from the company to the consumer’s issue
08	Company	String	Name of the company
09	State	String	
10	Zip Code 	String	
11	Tags	String	This gives additional detail of the consumer if Older American or Service member. 
12	Consumer consent provided?	String	
13	Submitted via?	String	Whether the complaint was submitted vis phone, fax, postal mail, web or a referral.
14	Date sent to the company	Datetime 	The day when the consumer sent the complaint. 
15	Company response to consumer	String	
16	Timely response?	String(Boolean) 	Whether the company was successful in giving a timely response
17	Consumer disputed?	String (Boolean)	Consumer satisfied or not
18	Complaint ID	String 	Unique ID attached to every complaint made

PROPOSED METHODOLOGY:
Exploratory data analysis will answer questions like:
(to name a few)
A)	Maximum complaints regarding which product?
B)	Maximum complaints from which area?
C)	Maximum complaints related to which Bank versus consumers satisfied or not?
For predicting whether consumers are satisfied or disputed over the bank services:
D)	Logistic Regression, Random Forest, Gradient Boosting

DELIVERABLE:
The project would be delivered in the form of a presentation with all visualizations and results. In addition, python jupyter notebooks and a report that would detail the approach used including the steps from Data wrangling to the machine learning algorithm used. 
