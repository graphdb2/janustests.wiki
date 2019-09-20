






import org.janusgraph.graphdb.database.management.ManagementSystem
graph = JanusGraphFactory.open('/home/janusgraph/janusgraph-silver-config/janusgraph.properties')
mgmt = graph.openManagement()
indexName = 'byAltKeys'
if (mgmt.getGraphIndex(indexName) == null)
{
mgmt.commit()

// getOpenTransactions
size = graph.getOpenTransactions().size();
// rollback all open getOpenTransactions
for(i=0;i<size;i++) {graph.getOpenTransactions().getAt(0).rollback()}


graph.getOpenTransactions()
graph.tx().rollback() //Never create new indexes while a transaction is active
mgmt = graph.openManagement()
altKeys = mgmt.getPropertyKey('_altkeys')

mgmt.buildIndex(indexName, Vertex.class).addKey(altKeys).buildCompositeIndex()
mgmt.commit()

//Wait for the index to become available
ManagementSystem.awaitGraphIndexStatus(graph, indexName).call()

//Reindex the existing data
mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.REINDEX).get()
mgmt.commit()

mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.ENABLE_INDEX)
mgmt.commit()

mgmt = graph.openManagement()
report = mgmt.awaitGraphIndexStatus(graph, indexName).status(SchemaStatus.ENABLED).call()
mgmt.rollback()

} else {
	mgmt.commit()
}
mgmt = graph.openManagement()
indexName = 'byEntityKey'
if (mgmt.getGraphIndex(indexName) == null)
{
mgmt.commit()

// getOpenTransactions
size = graph.getOpenTransactions().size();
// rollback all open getOpenTransactions
for(i=0;i<size;i++) {graph.getOpenTransactions().getAt(0).rollback()}


graph.getOpenTransactions()
graph.tx().rollback() //Never create new indexes while a transaction is active
mgmt = graph.openManagement()
entityKey = mgmt.getPropertyKey('EntityKey')

mgmt.buildIndex(indexName, Vertex.class).addKey(entityKey).buildCompositeIndex()
mgmt.commit()

//Wait for the index to become available
ManagementSystem.awaitGraphIndexStatus(graph, indexName).call()

//Reindex the existing data
mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.REINDEX).get()
mgmt.commit()

mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.ENABLE_INDEX)
mgmt.commit()

mgmt = graph.openManagement()
report = mgmt.awaitGraphIndexStatus(graph, indexName).status(SchemaStatus.ENABLED).call()
mgmt.rollback()

} else {
	mgmt.commit()
}
mgmt = graph.openManagement()
indexName = 'byHash'
if (mgmt.getGraphIndex(indexName) == null)
{
mgmt.commit()
// getOpenTransactions
size = graph.getOpenTransactions().size();
// rollback all open getOpenTransactions
for(i=0;i<size;i++) {graph.getOpenTransactions().getAt(0).rollback()}

graph.getOpenTransactions()
graph.tx().rollback() //Never create new indexes while a transaction is active
mgmt = graph.openManagement()
hash = mgmt.getPropertyKey('_hash')
mgmt.buildIndex(indexName, Vertex.class).addKey(hash).buildCompositeIndex()
mgmt.commit()

//Wait for the index to become available
ManagementSystem.awaitGraphIndexStatus(graph, indexName).call()

//Reindex the existing data
mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.REINDEX).get()
mgmt.commit()

mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.ENABLE_INDEX)
mgmt.commit()

mgmt = graph.openManagement()
report = mgmt.awaitGraphIndexStatus(graph, indexName).status(SchemaStatus.ENABLED).call()
mgmt.rollback()

} else {
	mgmt.commit()
}

mgmt = graph.openManagement()
indexName = 'edgesbyAllES'
if (mgmt.getGraphIndex(indexName) == null)
{
mgmt.commit()

graph.getOpenTransactions()
graph.tx().rollback() //Never create new indexes while a transaction is active
mgmt = graph.openManagement()

entityKey = mgmt.getPropertyKey('EntityKey')
hash = mgmt.getPropertyKey('_hash')
sourceName = mgmt.getPropertyKey('SourceName')
from = mgmt.getPropertyKey('from')
state = mgmt.getEdgeLabel('state')

mgmt.buildIndex(indexName, Edge.class).addKey(entityKey).addKey(hash, Mapping.STRING.asParameter()).addKey(sourceName).addKey(from).buildMixedIndex("janus")
mgmt.commit()

//Wait for the index to become available
ManagementSystem.awaitGraphIndexStatus(graph, indexName).call()

//Reindex the existing data
mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.REINDEX).get()
mgmt.commit()

mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.ENABLE_INDEX)
mgmt.commit()

mgmt = graph.openManagement()
report = mgmt.awaitGraphIndexStatus(graph, indexName).status(SchemaStatus.ENABLED).call()
mgmt.rollback()
} else {
	mgmt.commit()
}

mgmt = graph.openManagement()
indexName = 'vertexByAll'
if (mgmt.getGraphIndex(indexName) == null)
{
mgmt.commit()

graph.getOpenTransactions()
graph.tx().rollback() //Never create new indexes while a transaction is active
mgmt = graph.openManagement()

labelKey = mgmt.getPropertyKey('_label')
from =  mgmt.getPropertyKey('from')
shortName =  mgmt.getPropertyKey('ShortName')
fullName =  mgmt.getPropertyKey('FullName')
writeTime =  mgmt.getPropertyKey('WriteTime')
name =  mgmt.getPropertyKey('Name')
firstName =  mgmt.getPropertyKey('FirstName')
lastName =  mgmt.getPropertyKey('LastName')
fundType = mgmt.getPropertyKey('FundType')
counterPartyCategory = mgmt.getPropertyKey('CounterPartyCategory')
entityStatus = mgmt.getPropertyKey('EntityStatus')
legalEntityIdentifier = mgmt.getPropertyKey('LegalEntityIdentifier')
aliasType = mgmt.getPropertyKey('AliasType')
aliasValue = mgmt.getPropertyKey('AliasValue')
channelAccessCode = mgmt.getPropertyKey('ChannelAccessCode')
channelType = mgmt.getPropertyKey('ChannelType')
channelSubType = mgmt.getPropertyKey('ChannelSubType')
channelOptIn = mgmt.getPropertyKey('ChannelOptIn')

mgmt.buildIndex(indexName, Vertex.class) \
	.addKey(labelKey, Mapping.STRING.asParameter()) \
	.addKey(shortName, Mapping.TEXTSTRING.asParameter()) \
	.addKey(fullName, Mapping.TEXTSTRING.asParameter()) \
	.addKey(entityStatus, Mapping.TEXTSTRING.asParameter()) \
	.addKey(writeTime) \
	.addKey(from) \
	.addKey(name, Mapping.TEXTSTRING.asParameter()) \
	.addKey(firstName, Mapping.TEXTSTRING.asParameter()) \
	.addKey(lastName, Mapping.TEXTSTRING.asParameter()) \
	.addKey(fundType, Mapping.TEXTSTRING.asParameter()) \
	.addKey(counterPartyCategory, Mapping.TEXTSTRING.asParameter()) \
	.addKey(legalEntityIdentifier, Mapping.TEXTSTRING.asParameter()) \
	.addKey(aliasType, Mapping.TEXTSTRING.asParameter()) \
	.addKey(aliasValue, Mapping.TEXTSTRING.asParameter()) \
	.addKey(channelAccessCode, Mapping.TEXTSTRING.asParameter()) \
	.addKey(channelType) \
	.addKey(channelSubType) \
	.addKey(channelOptIn) \
	.buildMixedIndex("janus");

mgmt.commit()

//Wait for the index to become available
ManagementSystem.awaitGraphIndexStatus(graph, indexName).call()

//Reindex the existing data
mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.REINDEX).get()
mgmt.commit()

mgmt = graph.openManagement()
mgmt.updateIndex(mgmt.getGraphIndex(indexName), SchemaAction.ENABLE_INDEX)
mgmt.commit()

mgmt = graph.openManagement()
report = mgmt.awaitGraphIndexStatus(graph, indexName).status(SchemaStatus.ENABLED).call()
mgmt.rollback()
} else {
	mgmt.commit()
}
graph.close()

import org.janusgraph.graphdb.database.management.ManagementSystem
graph = JanusGraphFactory.open('/home/janusgraph/janusgraph-silver-config/janusgraph.properties')
graph.getOpenTransactions()
graph.tx().rollback() //Never create new indexes while a transaction is active
mgmt = graph.openManagement()
state = mgmt.getEdgeLabel('state')
if(state == null) {
    mgmt.makeEdgeLabel('state').make()
}
AliasOf = mgmt.getEdgeLabel('AliasOf')
if(AliasOf == null) {
    mgmt.makeEdgeLabel('AliasOf').make()
}
AliasOf = mgmt.getEdgeLabel('AliasOf')
if(AliasOf == null) {
    mgmt.makeEdgeLabel('AliasOf').make()
}
ChannelFor = mgmt.getEdgeLabel('ChannelFor')
if(ChannelFor == null) {
    mgmt.makeEdgeLabel('ChannelFor').make()
}
IsNaturalPerson = mgmt.getEdgeLabel('IsNaturalPerson')
if(IsNaturalPerson == null) {
    mgmt.makeEdgeLabel('IsNaturalPerson').make()
}
InternalRepresentativeOf = mgmt.getEdgeLabel('InternalRepresentativeOf')
if(InternalRepresentativeOf == null) {
    mgmt.makeEdgeLabel('InternalRepresentativeOf').make()
}
ParentOf = mgmt.getEdgeLabel('ParentOf')
if(ParentOf == null) {
    mgmt.makeEdgeLabel('ParentOf').make()
}
BelongTo = mgmt.getEdgeLabel('BelongTo')
if(BelongTo == null) {
    mgmt.makeEdgeLabel('BelongTo').make()
}
InterestOf = mgmt.getEdgeLabel('InterestOf')
if(InterestOf == null) {
    mgmt.makeEdgeLabel('InterestOf').make()
}
BelongTo = mgmt.getEdgeLabel('BelongTo')
if(BelongTo == null) {
    mgmt.makeEdgeLabel('BelongTo').make()
}
CollectSalesTo = mgmt.getEdgeLabel('CollectSalesTo')
if(CollectSalesTo == null) {
    mgmt.makeEdgeLabel('CollectSalesTo').make()
}
AssociateFundManager = mgmt.getEdgeLabel('AssociateFundManager')
if(AssociateFundManager == null) {
    mgmt.makeEdgeLabel('AssociateFundManager').make()
}
ManageBy = mgmt.getEdgeLabel('ManageBy')
if(ManageBy == null) {
    mgmt.makeEdgeLabel('ManageBy').make()
}
Alias = mgmt.getVertexLabel('Alias')
if(Alias == null) {
    mgmt.makeVertexLabel('Alias').make()
    mgmt.makeVertexLabel('AliasState').make()
}
CommunicationChannel = mgmt.getVertexLabel('CommunicationChannel')
if(CommunicationChannel == null) {
    mgmt.makeVertexLabel('CommunicationChannel').make()
    mgmt.makeVertexLabel('CommunicationChannelState').make()
}
Contact = mgmt.getVertexLabel('Contact')
if(Contact == null) {
    mgmt.makeVertexLabel('Contact').make()
    mgmt.makeVertexLabel('ContactState').make()
}
InternalRepresentative = mgmt.getVertexLabel('InternalRepresentative')
if(InternalRepresentative == null) {
    mgmt.makeVertexLabel('InternalRepresentative').make()
    mgmt.makeVertexLabel('InternalRepresentativeState').make()
}
LegalEntity = mgmt.getVertexLabel('LegalEntity')
if(LegalEntity == null) {
    mgmt.makeVertexLabel('LegalEntity').make()
    mgmt.makeVertexLabel('LegalEntityState').make()
}
LegalEntityDivision = mgmt.getVertexLabel('LegalEntityDivision')
if(LegalEntityDivision == null) {
    mgmt.makeVertexLabel('LegalEntityDivision').make()
    mgmt.makeVertexLabel('LegalEntityDivisionState').make()
}
NaturalPerson = mgmt.getVertexLabel('NaturalPerson')
if(NaturalPerson == null) {
    mgmt.makeVertexLabel('NaturalPerson').make()
    mgmt.makeVertexLabel('NaturalPersonState').make()
}
ProductInterest = mgmt.getVertexLabel('ProductInterest')
if(ProductInterest == null) {
    mgmt.makeVertexLabel('ProductInterest').make()
    mgmt.makeVertexLabel('ProductInterestState').make()
}
TradingCounterParty = mgmt.getVertexLabel('TradingCounterParty')
if(TradingCounterParty == null) {
    mgmt.makeVertexLabel('TradingCounterParty').make()
    mgmt.makeVertexLabel('TradingCounterPartyState').make()
}
if(mgmt.getPropertyKey('EntityKey') == null) {
    mgmt.makePropertyKey('EntityKey').dataType(String.class).cardinality(Cardinality.SET).make()
}
if(mgmt.getPropertyKey('_keytype') == null) {
    mgmt.makePropertyKey('_keytype').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_altkeys') == null) {
    mgmt.makePropertyKey('_altkeys').dataType(String.class).cardinality(Cardinality.SET).make()
}
if(mgmt.getPropertyKey('_hash') == null) {
    mgmt.makePropertyKey('_hash').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SourceName') == null) {
    mgmt.makePropertyKey('SourceName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('WriteTime') == null) {
    mgmt.makePropertyKey('WriteTime').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('from') == null) {
    mgmt.makePropertyKey('from').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_label') == null) {
    mgmt.makePropertyKey('_label').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_fromNodeKey') == null) {
    mgmt.makePropertyKey('_fromNodeKey').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_toNodeKey') == null) {
    mgmt.makePropertyKey('_toNodeKey').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_toNodeKeyValue') == null) {
    mgmt.makePropertyKey('_toNodeKeyValue').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_fromNode') == null) {
    mgmt.makePropertyKey('_fromNode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_key') == null) {
    mgmt.makePropertyKey('_key').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_toNode') == null) {
    mgmt.makePropertyKey('_toNode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('_edgeGroupingKey') == null) {
    mgmt.makePropertyKey('_edgeGroupingKey').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('EntityKey') == null) {
    mgmt.makePropertyKey('EntityKey').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('AliasType') == null) {
    mgmt.makePropertyKey('AliasType').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('AliasValue') == null) {
    mgmt.makePropertyKey('AliasValue').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('LegalEntityId') == null) {
    mgmt.makePropertyKey('LegalEntityId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ContactId') == null) {
    mgmt.makePropertyKey('ContactId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('from') == null) {
    mgmt.makePropertyKey('from').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('AckId') == null) {
    mgmt.makePropertyKey('AckId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelType') == null) {
    mgmt.makePropertyKey('ChannelType').dataType(Integer.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelSubType') == null) {
    mgmt.makePropertyKey('ChannelSubType').dataType(Integer.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelOptIn') == null) {
    mgmt.makePropertyKey('ChannelOptIn').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelOptInDate') == null) {
    mgmt.makePropertyKey('ChannelOptInDate').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelAccessCode') == null) {
    mgmt.makePropertyKey('ChannelAccessCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelAddressLines') == null) {
    mgmt.makePropertyKey('ChannelAddressLines').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelPostalCode') == null) {
    mgmt.makePropertyKey('ChannelPostalCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelState') == null) {
    mgmt.makePropertyKey('ChannelState').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelCity') == null) {
    mgmt.makePropertyKey('ChannelCity').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ChannelCounty') == null) {
    mgmt.makePropertyKey('ChannelCounty').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CountryName') == null) {
    mgmt.makePropertyKey('CountryName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CountryCode') == null) {
    mgmt.makePropertyKey('CountryCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('WorkWithNucleusId') == null) {
    mgmt.makePropertyKey('WorkWithNucleusId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('LastModified') == null) {
    mgmt.makePropertyKey('LastModified').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('LastModifiedBy') == null) {
    mgmt.makePropertyKey('LastModifiedBy').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('NaturalPersonId') == null) {
    mgmt.makePropertyKey('NaturalPersonId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Status') == null) {
    mgmt.makePropertyKey('Status').dataType(Integer.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Comments') == null) {
    mgmt.makePropertyKey('Comments').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('EcdId') == null) {
    mgmt.makePropertyKey('EcdId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SsoId') == null) {
    mgmt.makePropertyKey('SsoId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ShortName') == null) {
    mgmt.makePropertyKey('ShortName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FullName') == null) {
    mgmt.makePropertyKey('FullName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('EntityType') == null) {
    mgmt.makePropertyKey('EntityType').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('EntitySubType') == null) {
    mgmt.makePropertyKey('EntitySubType').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('EntityStatus') == null) {
    mgmt.makePropertyKey('EntityStatus').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CIS Code of Immediate Risk Parent') == null) {
    mgmt.makePropertyKey('CIS Code of Immediate Risk Parent').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Parent EntityKey') == null) {
    mgmt.makePropertyKey('Parent EntityKey').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('LegalEntityIdentifier') == null) {
    mgmt.makePropertyKey('LegalEntityIdentifier').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CompanyRegistrationNumber') == null) {
    mgmt.makePropertyKey('CompanyRegistrationNumber').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ABNGlobalIdentifier') == null) {
    mgmt.makePropertyKey('ABNGlobalIdentifier').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DunAndBradstreetNumber') == null) {
    mgmt.makePropertyKey('DunAndBradstreetNumber').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('IsOrganisationInternal') == null) {
    mgmt.makePropertyKey('IsOrganisationInternal').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Sic6Code') == null) {
    mgmt.makePropertyKey('Sic6Code').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Sic6Description') == null) {
    mgmt.makePropertyKey('Sic6Description').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CoiCountryName') == null) {
    mgmt.makePropertyKey('CoiCountryName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CoiCountryCode') == null) {
    mgmt.makePropertyKey('CoiCountryCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CorCountryName') == null) {
    mgmt.makePropertyKey('CorCountryName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CorCountryCode') == null) {
    mgmt.makePropertyKey('CorCountryCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodUSPersonDerived') == null) {
    mgmt.makePropertyKey('DodUSPersonDerived').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsEligibleContractParticipant') == null) {
    mgmt.makePropertyKey('DodIsEligibleContractParticipant').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsSpecialEntity') == null) {
    mgmt.makePropertyKey('DodIsSpecialEntity').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsSubjectToERISA') == null) {
    mgmt.makePropertyKey('DodIsSubjectToERISA').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsDisclosureApproved') == null) {
    mgmt.makePropertyKey('DodIsDisclosureApproved').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsConduitAffiliate') == null) {
    mgmt.makePropertyKey('DodIsConduitAffiliate').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsCoveredSwapEntity') == null) {
    mgmt.makePropertyKey('DodIsCoveredSwapEntity').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsForeignCoveredSwapEntity') == null) {
    mgmt.makePropertyKey('DodIsForeignCoveredSwapEntity').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsFinancialEndUser') == null) {
    mgmt.makePropertyKey('DodIsFinancialEndUser').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodFinancialEndUserRiskLevel') == null) {
    mgmt.makePropertyKey('DodFinancialEndUserRiskLevel').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsFinancialEntity') == null) {
    mgmt.makePropertyKey('DodIsFinancialEntity').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsActiveFund') == null) {
    mgmt.makePropertyKey('DodIsActiveFund').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsThirdPartySubaccount') == null) {
    mgmt.makePropertyKey('DodIsThirdPartySubaccount').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsCategory2Entity') == null) {
    mgmt.makePropertyKey('DodIsCategory2Entity').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodSwapRegistration') == null) {
    mgmt.makePropertyKey('DodSwapRegistration').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodEndUserExemptionEligible') == null) {
    mgmt.makePropertyKey('DodEndUserExemptionEligible').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodSECCentralIndexKeyNumber') == null) {
    mgmt.makePropertyKey('DodSECCentralIndexKeyNumber').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodFinancialEntityExceptionType') == null) {
    mgmt.makePropertyKey('DodFinancialEntityExceptionType').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodFinancialObligationsMet') == null) {
    mgmt.makePropertyKey('DodFinancialObligationsMet').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsSECIssuerOrFiler') == null) {
    mgmt.makePropertyKey('DodIsSECIssuerOrFiler').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DodIsElectionApprovalReceived') == null) {
    mgmt.makePropertyKey('DodIsElectionApprovalReceived').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SECIIs15a6Eligible') == null) {
    mgmt.makePropertyKey('SECIIs15a6Eligible').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SECIClassification15a6Category') == null) {
    mgmt.makePropertyKey('SECIClassification15a6Category').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SECIClassification15a6Evidence') == null) {
    mgmt.makePropertyKey('SECIClassification15a6Evidence').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('MASIIsDisclosureApproved') == null) {
    mgmt.makePropertyKey('MASIIsDisclosureApproved').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FATCAClassificationCode') == null) {
    mgmt.makePropertyKey('FATCAClassificationCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FATCAUSPerson') == null) {
    mgmt.makePropertyKey('FATCAUSPerson').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FATCAWithholdTax') == null) {
    mgmt.makePropertyKey('FATCAWithholdTax').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CisCode') == null) {
    mgmt.makePropertyKey('CisCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Parent CisCode') == null) {
    mgmt.makePropertyKey('Parent CisCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Name') == null) {
    mgmt.makePropertyKey('Name').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('AddressLines') == null) {
    mgmt.makePropertyKey('AddressLines').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('PostalCode') == null) {
    mgmt.makePropertyKey('PostalCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('State') == null) {
    mgmt.makePropertyKey('State').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('City') == null) {
    mgmt.makePropertyKey('City').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('County') == null) {
    mgmt.makePropertyKey('County').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('LegalEntityClassificationType') == null) {
    mgmt.makePropertyKey('LegalEntityClassificationType').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DateOfLegalEntityClassification') == null) {
    mgmt.makePropertyKey('DateOfLegalEntityClassification').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ReasonClassificationNotRequired') == null) {
    mgmt.makePropertyKey('ReasonClassificationNotRequired').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('AuthorisedBy') == null) {
    mgmt.makePropertyKey('AuthorisedBy').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('MifidClientCategory') == null) {
    mgmt.makePropertyKey('MifidClientCategory').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('MifidClassification') == null) {
    mgmt.makePropertyKey('MifidClassification').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('MoneyLaunderingCountryCodes') == null) {
    mgmt.makePropertyKey('MoneyLaunderingCountryCodes').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FirstName') == null) {
    mgmt.makePropertyKey('FirstName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('LastName') == null) {
    mgmt.makePropertyKey('LastName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('PreferredName') == null) {
    mgmt.makePropertyKey('PreferredName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Title') == null) {
    mgmt.makePropertyKey('Title').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('PassportNumber') == null) {
    mgmt.makePropertyKey('PassportNumber').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('NationalIdNumber') == null) {
    mgmt.makePropertyKey('NationalIdNumber').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ReasonForPII') == null) {
    mgmt.makePropertyKey('ReasonForPII').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('DateOfBirth') == null) {
    mgmt.makePropertyKey('DateOfBirth').dataType(Long.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CountryOfNationalityCountryName') == null) {
    mgmt.makePropertyKey('CountryOfNationalityCountryName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CountryOfNationalityCountryCode') == null) {
    mgmt.makePropertyKey('CountryOfNationalityCountryCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CountryOfResidenceCountryName') == null) {
    mgmt.makePropertyKey('CountryOfResidenceCountryName').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CountryOfResidenceCountryCode') == null) {
    mgmt.makePropertyKey('CountryOfResidenceCountryCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('UsPerson') == null) {
    mgmt.makePropertyKey('UsPerson').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('MifidCompliant') == null) {
    mgmt.makePropertyKey('MifidCompliant').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('IsGreenwichVoter') == null) {
    mgmt.makePropertyKey('IsGreenwichVoter').dataType(Boolean.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Product') == null) {
    mgmt.makePropertyKey('Product').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SubProduct') == null) {
    mgmt.makePropertyKey('SubProduct').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('ImmediateParentLegalEntityCisCode') == null) {
    mgmt.makePropertyKey('ImmediateParentLegalEntityCisCode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('SaleParentLegalEntityCiscode') == null) {
    mgmt.makePropertyKey('SaleParentLegalEntityCiscode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FundManagerLegalEntityCiscode') == null) {
    mgmt.makePropertyKey('FundManagerLegalEntityCiscode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FundTradingCounterPartyParentCiscode') == null) {
    mgmt.makePropertyKey('FundTradingCounterPartyParentCiscode').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('Parent NucleusId') == null) {
    mgmt.makePropertyKey('Parent NucleusId').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('CounterPartyCategory') == null) {
    mgmt.makePropertyKey('CounterPartyCategory').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('FundType') == null) {
    mgmt.makePropertyKey('FundType').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
if(mgmt.getPropertyKey('BusinessOrigin') == null) {
    mgmt.makePropertyKey('BusinessOrigin').dataType(String.class).cardinality(Cardinality.SINGLE).make()
}
mgmt.commit()
graph.close()


