****Introduction
To know how to implement logistic regression with a new dataset,and need to show the graph in tensorflow.

***Objectives
The target for this lab is for us to figure out how to utilize logistic regression in Tensorflow

***Methods

I pick IRIS dataset from sklean. I will utilize pandas dataframe to set up the IRIS information I stack from sklean. At that point I will extricate the two features and marks out from dataframe. To make calculation simpler, I utilize one hot encoding for the two features and names. To test the accuracy of the model, I split the information into training and testing datasets. Now, I complete the data preparation phase. At that point I build the model with logistic regression. Then calculated loss function. . So as to enhance the model, I likewise create the optimizer with gradient descent and  to limit the loss. Now, both the data and model are prepared to be utilized. At that point I make a TensorFlow session to prepare the logistic regression show with preparing data at that point test the exactness of the prepared model against the testing information

***Workflow
Preparing the data.
Extracting the labels and feautures
One hot encoding
Splitting the data into training and testing.
Construct a model.
Prepare the model against training data
Figure the accuracy of the model against testing information 
The dataset I use for this lab is IRIS dataset from sklean. This dataset contains 3 one of a kind sorts of irises' petal and sepal length (more data on this dataset).


Parameters
Number of execution: 120 (the size of the dataset)
Learning rate for optimizer: 0.002


***Evaluation

loaded iris dataset ,and converted into dataframe

To make the calculation more proficient, I push the features and labels into one hot encoder at that point encode the two features and labels  before I push them to the model. Thusly, it will accelerate the calculation time for the model and spare assets.

I split the data into 80% of training data and 20% of testing data to test the accuracy. 

I make a few factors here for building the logistic model and testing for precision of the model

I create the loss function and optimizer for the logistic regression. The loss function will be use against labels and logts. The optimizer will use gradient descent to minimize the loss.


Output will be

(Iteration,Loss):(1,0.8788898468017579)
(Iteration,Loss):(2,0.8746827840805054)
(Iteration,Loss):(3,0.8704463124275208)
(Iteration,Loss):(4,0.8661827953656515)
(Iteration,Loss):(5,0.8618949135144551)
(Iteration,Loss):(6,0.8575856304168701)
(Iteration,Loss):(7,0.8532582982381185)
(Iteration,Loss):(8,0.8489163692792256)
(Iteration,Loss):(9,0.8445636955897013)
(Iteration,Loss):(10,0.8402043024698893)
(Iteration,Loss):(11,0.8358424115180969)
(Iteration,Loss):(12,0.8314823341369629)
(Iteration,Loss):(13,0.8271285899480184)
(Iteration,Loss):(14,0.8227856926123301)
(Iteration,Loss):(15,0.818458153406779)
(Iteration,Loss):(16,0.8141504812240601)
(Iteration,Loss):(17,0.8098671090602875)
(Iteration,Loss):(18,0.8056123220920562)
(Iteration,Loss):(19,0.8013902906576792)
(Iteration,Loss):(20,0.7972048799196879)
(Iteration,Loss):(21,0.7930598473548889)
(Iteration,Loss):(22,0.7889586146672567)
(Iteration,Loss):(23,0.7849043571949005)
(Iteration,Loss):(24,0.7808999049663544)
(Iteration,Loss):(25,0.7769478336970012)
(Iteration,Loss):(26,0.7730503527323405)
(Iteration,Loss):(27,0.769209463596344)
(Iteration,Loss):(28,0.7654267954826355)
(Iteration,Loss):(29,0.7617036644617716)
(Iteration,Loss):(30,0.7580411601066589)
(Iteration,Loss):(31,0.754440054098765)
(Iteration,Loss):(32,0.750900942881902)
(Iteration,Loss):(33,0.7474241256713867)
(Iteration,Loss):(34,0.7440096966425578)
(Iteration,Loss):(35,0.7406576251983643)
(Iteration,Loss):(36,0.7373676530520121)
(Iteration,Loss):(37,0.734139324426651)
(Iteration,Loss):(38,0.7309722105662028)
(Iteration,Loss):(39,0.7278656037648519)
(Iteration,Loss):(40,0.724818738301595)
(Iteration,Loss):(41,0.7218308405081431)
(Iteration,Loss):(42,0.7189009646574657)
(Iteration,Loss):(43,0.7160281773408254)
(Iteration,Loss):(44,0.713211445013682)
(Iteration,Loss):(45,0.710449792544047)
(Iteration,Loss):(46,0.7077420783042908)
(Iteration,Loss):(47,0.7050872770945231)
(Iteration,Loss):(48,0.7024842965602874)
(Iteration,Loss):(49,0.6999319863319396)
(Iteration,Loss):(50,0.6974292918046315)
(Iteration,Loss):(51,0.6949751182397207)
(Iteration,Loss):(52,0.6925684130191803)
(Iteration,Loss):(53,0.6902080070972443)
(Iteration,Loss):(54,0.6878929340839386)
(Iteration,Loss):(55,0.6856221226851146)
(Iteration,Loss):(56,0.68339453180631)
(Iteration,Loss):(57,0.6812092173099518)
(Iteration,Loss):(58,0.6790651289621988)
(Iteration,Loss):(59,0.6769613361358643)
(Iteration,Loss):(60,0.6748969455560049)
(Iteration,Loss):(61,0.672870994011561)
(Iteration,Loss):(62,0.6708826224009196)
(Iteration,Loss):(63,0.6689309310913086)
(Iteration,Loss):(64,0.6670150514443716)
(Iteration,Loss):(65,0.6651342205206553)
(Iteration,Loss):(66,0.66328759709994)
(Iteration,Loss):(67,0.6614744126796722)
(Iteration,Loss):(68,0.6596938872337341)
(Iteration,Loss):(69,0.6579452633857727)
(Iteration,Loss):(70,0.6562279136975606)
(Iteration,Loss):(71,0.654540995756785)
(Iteration,Loss):(72,0.6528839182853698)
(Iteration,Loss):(73,0.6512560164928436)
(Iteration,Loss):(74,0.649656591018041)
(Iteration,Loss):(75,0.6480850104490916)
(Iteration,Loss):(76,0.6465407196680705)
(Iteration,Loss):(77,0.6450230403741201)
(Iteration,Loss):(78,0.6435314305623372)
(Iteration,Loss):(79,0.6420653267701467)
(Iteration,Loss):(80,0.6406241337458293)
(Iteration,Loss):(81,0.6392073321342469)
(Iteration,Loss):(82,0.6378143795331319)
(Iteration,Loss):(83,0.636444787979126)
(Iteration,Loss):(84,0.6350980333487193)
(Iteration,Loss):(85,0.6337736034393311)
(Iteration,Loss):(86,0.6324710734685262)
(Iteration,Loss):(87,0.6311899344126384)
(Iteration,Loss):(88,0.629929735660553)
(Iteration,Loss):(89,0.6286900353431701)
(Iteration,Loss):(90,0.6274703788757324)
(Iteration,Loss):(91,0.6262703971068064)
(Iteration,Loss):(92,0.625089570681254)
(Iteration,Loss):(93,0.6239276111125946)
(Iteration,Loss):(94,0.6227840324242909)
(Iteration,Loss):(95,0.6216585254669189)
(Iteration,Loss):(96,0.6205506511529286)
(Iteration,Loss):(97,0.6194600784778594)
(Iteration,Loss):(98,0.6183864410718282)
(Iteration,Loss):(99,0.6173293463389079)
(Iteration,Loss):(100,0.6162885026137034)
(Iteration,Loss):(101,0.6152635602156321)
(Iteration,Loss):(102,0.6142541805903117)
(Iteration,Loss):(103,0.6132600756486257)
(Iteration,Loss):(104,0.6122809016704559)
(Iteration,Loss):(105,0.6113163312276204)
(Iteration,Loss):(106,0.6103661334514618)
(Iteration,Loss):(107,0.6094299455483755)
(Iteration,Loss):(108,0.6085075255235036)
(Iteration,Loss):(109,0.6075986162821452)
(Iteration,Loss):(110,0.6067028760910034)
(Iteration,Loss):(111,0.6058201078573863)
(Iteration,Loss):(112,0.6049500254789988)
(Iteration,Loss):(113,0.6040923670927684)
(Iteration,Loss):(114,0.6032468978563944)
(Iteration,Loss):(115,0.6024133865038553)
(Iteration,Loss):(116,0.6015916005770365)
(Iteration,Loss):(117,0.6007812535762787)
(Iteration,Loss):(118,0.5999821949005127)
(Iteration,Loss):(119,0.5991941678524018)
(Iteration,Loss):(120,0.5984169514973958)
(Iteration,Loss):(121,0.5976503682136536)
(Iteration,Loss):(122,0.596894162495931)
(Iteration,Loss):(123,0.5961481753985087)
(Iteration,Loss):(124,0.5954122193654379)
(Iteration,Loss):(125,0.5946860698858897)
(Iteration,Loss):(126,0.5939695580800375)
(Iteration,Loss):(127,0.5932624745368957)
(Iteration,Loss):(128,0.5925646920998892)
(Iteration,Loss):(129,0.5918759866555532)
(Iteration,Loss):(130,0.591196234623591)
(Iteration,Loss):(131,0.590525229771932)
(Iteration,Loss):(132,0.5898628290494283)
(Iteration,Loss):(133,0.5892088727156322)
(Iteration,Loss):(134,0.5885632089773813)
(Iteration,Loss):(135,0.5879256769021353)
(Iteration,Loss):(136,0.5872961139678955)
(Iteration,Loss):(137,0.5866743950049083)
(Iteration,Loss):(138,0.5860603948434194)
(Iteration,Loss):(139,0.5854539382457733)
(Iteration,Loss):(140,0.5848549123605092)
(Iteration,Loss):(141,0.5842631808916727)
(Iteration,Loss):(142,0.5836786206563314)
(Iteration,Loss):(143,0.5831010953585307)
(Iteration,Loss):(144,0.5825304798285167)
(Iteration,Loss):(145,0.5819666540622711)
(Iteration,Loss):(146,0.5814094984531403)
(Iteration,Loss):(147,0.5808588814735413)
(Iteration,Loss):(148,0.580314747095108)
(Iteration,Loss):(149,0.5797769065697987)
(Iteration,Loss):(150,0.5792453265190125)
Model accuracy: 0.96666664

***Conclusion
The accuracy is 0.96 , which is very high ,this means we can accurately calculate the features and labels,If the hyperparameter is changed(increased) the accuracy is decreased to 93 percent.
