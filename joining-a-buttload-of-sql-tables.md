method 1: left join or inner join
```sql
SELECT
  invoice.*,
  invoice_paymentt.*,
  GROUP_CONCAT(invoice_items.item_id) AS `Invoice_items`
FROM invoice 
LEFT JOIN invoice_items ON invoice.invoice_id = invoice_items.invoice_id
left join invoice_paymentt on invoice_paymentt.invoice_id = invoice_items.invoice_id
where invoice.invoice_id=1
GROUP BY invoice.invoice_id

```

method2:
regular join
```sql
select invoice.*, invoice_paymentt.*, GROUP_CONCAT(invoice_items.item_id) as 'InvoiceItems' 
from invoice, invoice_paymentt, invoice_items 
where invoice.invoice_id=invoice_items.invoice_id and invoice_paymentt.invoice_id=invoice.invoice_id and invoice.invoice_id=1 
group by invoice.invoice_id
```

in Yii,
```php
        $cmd = 'select invoice.*, invoice_paymentt.*,
            GROUP_CONCAT(invoice_items.item_id) as \'InvoiceItems\' 
            from invoice, invoice_items, invoice_paymentt where invoice.invoice_id=invoice_items.invoice_id and invoice.invoice_id=invoice_paymentt.invoice_id group by invoice.invoice_id';
        $conn = Yii::$app->getDb();
        $command = $conn->createCommand($cmd);
        $result = $command->queryAll();
        $array = [];
        foreach($result as $r){

            //start invoice_items dealing
            $temp = $r;
            $invoice_id = $temp['InvoiceItems'];
            $invoice_id_array = explode(',', $invoice_id);
            unset($temp['InvoiceItems']);
            $i=0;
            foreach($invoice_id_array as $k){
                $modelArr=[];
                $model= InvoiceItems::findOne(['item_id'=>$k]);
                $j=0;
                foreach ($model as $key => $value) {
                    $modelArr[$key]=$value;
                    $j++;
                }
                $temp['InvoiceItem'][$i]= $modelArr;
                
                $i++;
            }//end invoice_item dealing

            array_push($array, $temp);
        }
        var_dump(json_encode($array));
```