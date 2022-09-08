Create source and target connection info select authentication based on requirement
`$sourceConnInfo = New-AzDataMigrationConnectionInfo -ServerType SQL -DataSource $Sourceserver -AuthType SqlAuthentication -TrustServerCertificate:$true
$targetConnInfo = New-AzDataMigrationConnectionInfo -ServerType SQL -DataSource $servername -AuthType SqlAuthentication -TrustServerCertificate:$true`

Give Database names as parameter
`$databasename = @("Database1","Database2","Database3")`

Create a migration Project
`New-AzDataMigrationProject -Name $ProjectName -Location $location -ResourceGroupName $resourcegroupname -ServiceName $serviceName -SourceType SQL -TargetType SQLDB -SourceConnection $sourceConnInfo -TargetConnection $targetConnInfo -DatabaseInfo $dbList`

Create the table map automatically and database selection.
` 
#create table map
$tableMap = New-Object 'system.collections.generic.dictionary[string,string]'

$tableList = [System.Collections.ArrayList]@()

$dbSelectedList = [System.Collections.ArrayList]@()
For ($i=0; $i -lt $databasename.Length; $i++) {

$tableList=Invoke-Sqlcmd -ServerInstance $Sourceserver -Database $databasename[$i] -Query $selectdata

For ($j=0; $j -lt $tableList.Length; $j++) {

$tableMap.Add($tableList.ItemArray[$j],$tableList.ItemArray[$j])

}
$selectedDb = New-AzDataMigrationSelectedDB -MigrateSqlServerSqlDb -Name $databasename[$i] -TargetDatabaseName $databasename[$i] -TableMap $tableMap
$dbSelectedList.Add($selectedDb)
}
#run a task
$MyTask = New-AzDataMigrationTask -Name "MyDMSTask" -ResourceGroupName $resourcegroupname -ServiceName $service.Name -ProjectName $project.Name -TaskType MigrateSqlServerSqlDb -SourceCred $sourceCred -TargetCred $targetCred -SourceConnection $sourceConnInfo -TargetConnection $targetConnInfo -SelectedDatabase $selectedDb
`

Monitor the run

` $mytask =get-azurermdmstask -Name $migTask.Name -ServiceName $serviceName -ProjectName $projectName -ResourceGroupName $resourcegroupname
 if (($mytask.ProjectTask.Properties.State -eq "Running") -or ($mytask.ProjectTask.Properties.State -eq "Queued")) {
 Start-Sleep -s 15
 }`



