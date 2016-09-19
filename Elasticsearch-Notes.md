# Elasticsearch Notes

Elasticsearch: bool filter
"bool" filter is used to combine other filters. “bool” filter is composed of three sections;
----
{
   "bool" : {
      "must" :     [],
      "should" :   [],
      "must_not" : [],
   }
}
----
“must” clause is equivalent of &&(Logical AND) operator in java.
“should” clause is equivalent of ||(Logical OR) operator in java
“must_not” clause is equivalent of !(Logical NOT) operator in java

 “must”, “should”, “must_not” sections are optional, you can use any one/two/three sections. Each section “must”, “should”, “must_not” can contain more than one filter.