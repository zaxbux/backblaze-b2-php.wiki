# Backblaze B2 API Error Codes

## **HTTP 400** (Bad Request)

### Code `bad_request`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_authorize_account</th>
			<td rowspan="29">The request had the wrong fields or illegal values. The message returned with the error will describe the problem.</td>
		</tr>
		<tr>
			<th>b2_cancel_large_file</th>
		</tr>
		<tr>
			<th>b2_copy_file</th>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_create_bucket</th>
		</tr>
		<tr>
			<th>b2_create_key</th>
		</tr>
		<tr>
			<th>b2_delete_bucket</th>
		</tr>
		<tr>
			<th>b2_delete_file_version</th>
		</tr>
		<tr>
			<th>b2_delete_key</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
		<tr>
			<th>b2_finish_large_file</th>
		</tr>
		<tr>
			<th>b2_get_download_authorization</th>
		</tr>
		<tr>
			<th>b2_get_file_info</th>
		</tr>
		<tr>
			<th>b2_get_upload_part_url</th>
		</tr>
		<tr>
			<th>b2_get_upload_url</th>
		</tr>
		<tr>
			<th>b2_hide_file</th>
		</tr>
		<tr>
			<th>b2_list_buckets</th>
		</tr>
		<tr>
			<th>b2_list_file_names</th>
		</tr>
		<tr>
			<th>b2_list_file_versions</th>
		</tr>
		<tr>
			<th>b2_list_keys</th>
		</tr>
		<tr>
			<th>b2_list_parts</th>
		</tr>
		<tr>
			<th>b2_list_unfinished_large_files</th>
		</tr>
		<tr>
			<th>b2_start_large_file</th>
		</tr>
		<tr>
			<th>b2_update_bucket</th>
		</tr>
		<tr>
			<th>b2_update_file_legal_hold</th>
		</tr>
		<tr>
			<th>b2_update_file_retention</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
		</tr>
		<tr>
			<th>b2_upload_part</th>
		</tr>
	</tbody>
</table>

### Code `too_many_buckets`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_create_bucket</th>
			<td>The account is already at the maximum bucket count.</td>
		</tr>
	</tbody>
</table>

### Code `duplicate_bucket_name`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_create_bucket</th>
			<td>Bucket name is already in use.</td>
		</tr>
	</tbody>
</table>

### Code `file_not_present`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_delete_file_version</th>
			<td>A file with <code>fileId</code> and <code>fileName</code> is not present.</td>
		</tr>
	</tbody>
</table>

### Code `out_of_range`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_list_file_names</th>
			<td rowspan="2"><code>maxFileCount</code> out of range.</td>
		</tr>
		<tr>
			<th>b2_list_file_versions</th>
		</tr>
	</tbody>
</table>

### Code `invalid_bucket_id`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_list_file_names</th>
			<td rowspan="2">Invalid <code>bucketId</code></td>
		</tr>
		<tr>
			<th>b2_list_file_versions</th>
		</tr>
	</tbody>
</table>

### Code `bad_bucket_id`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_delete_file_version</th>
			<td rowspan="3">A bucket with <code>bucketId</code> does not exist.</td>
		</tr>
		<tr>
			<th>b2_finish_large_file</th>
		</tr>
		<tr>
			<th>b2_start_large_file</th>
		</tr>
	</tbody>
</table>

### Code `invalid_file_id`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_list_file_versions</th>
			<td>Invalid <code>startFileId</code>.</td>
		</tr>
	</tbody>
</table>

## **HTTP 401** (Unauthorized)

### Code `unsupported`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_authorize_account</th>
			<td>The <code>applicationKeyId</code> is valid, but cannot be used with this version of the B2 API. The message contains information about what the problem is.</td>
		</tr>
	</tbody>
</table>

### Code `unauthorized`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_authorize_account</th>
			<td>The <code>applicationKeyId</code> and/or the <code>applicationKey</code> are wrong.</td>
		</tr>
		<tr>
			<th>b2_cancel_large_file</th>
			<td rowspan="27">The authorization token used is valid, but does not authorize this call with these parameters. The capabilities of an authorization token are determined by the application key used with <strong>b2_authorize_account</strong>.</td>
		</tr>
		<tr>
			<th>b2_copy_file</th>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_create_bucket</th>
		</tr>
		<tr>
			<th>b2_create_key</th>
		</tr>
		<tr>
			<th>b2_delete_bucket</th>
		</tr>
		<tr>
			<th>b2_delete_file_version</th>
		</tr>
		<tr>
			<th>b2_delete_key</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
		<tr>
			<th>b2_finish_large_file</th>
		</tr>
		<tr>
			<th>b2_get_download_authorization</th>
		</tr>
		<tr>
			<th>b2_get_file_info</th>
		</tr>
		<tr>
			<th>b2_get_upload_part_url</th>
		</tr>
		<tr>
			<th>b2_get_upload_url</th>
		</tr>
		<tr>
			<th>b2_hide_file</th>
		</tr>
		<tr>
			<th>b2_list_buckets</th>
		</tr>
		<tr>
			<th>b2_list_file_names</th>
		</tr>
		<tr>
			<th>b2_list_file_versions</th>
		</tr>
		<tr>
			<th>b2_list_keys</th>
		</tr>
		<tr>
			<th>b2_list_parts</th>
		</tr>
		<tr>
			<th>b2_list_unfinished_large_files</th>
		</tr>
		<tr>
			<th>b2_start_large_file</th>
		</tr>
		<tr>
			<th>b2_update_file_legal_hold</th>
		</tr>
		<tr>
			<th>b2_update_file_retention</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
		</tr>
		<tr>
			<th>b2_upload_part</th>
		</tr>
	</tbody>
</table>

### Code `bad_auth_token`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_cancel_large_file</th>
			<td rowspan="25">The authorization token used is not valid. Call <strong>b2_authorize_account</strong> again to either get a new one, or an error message describing the problem.</td>
		</tr>
		<tr>
			<th>b2_copy_file</th>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_create_bucket</th>
		</tr>
		<tr>
			<th>b2_create_key</th>
		</tr>
		<tr>
			<th>b2_delete_bucket</th>
		</tr>
		<tr>
			<th>b2_delete_file_version</th>
		</tr>
		<tr>
			<th>b2_delete_key</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
		<tr>
			<th>b2_finish_large_file</th>
		</tr>
		<tr>
			<th>b2_get_download_authorization</th>
		</tr>
		<tr>
			<th>b2_get_file_info</th>
		</tr>
		<tr>
			<th>b2_get_upload_part_url</th>
		</tr>
		<tr>
			<th>b2_get_upload_url</th>
		</tr>
		<tr>
			<th>b2_hide_file</th>
		</tr>
		<tr>
			<th>b2_list_buckets</th>
		</tr>
		<tr>
			<th>b2_list_file_names</th>
		</tr>
		<tr>
			<th>b2_list_file_versions</th>
		</tr>
		<tr>
			<th>b2_list_keys</th>
		</tr>
		<tr>
			<th>b2_list_parts</th>
		</tr>
		<tr>
			<th>b2_list_unfinished_large_files</th>
		</tr>
		<tr>
			<th>b2_start_large_file</th>
		</tr>
		<tr>
			<th>b2_update_file_legal_hold</th>
		</tr>
		<tr>
			<th>b2_update_file_retention</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
			<td>The auth token used is not valid. Call <code>b2_get_upload_url</code> again to get a new one.</td>
		</tr>
		<tr>
			<th>b2_upload_part</th>
			<td>The auth token used is not valid. Call <code>b2_get_upload_part_url</code> again to get a new one.</td>
		</tr>
	</tbody>
</table>

### Code `expired_auth_token`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_cancel_large_file</th>
			<td rowspan="25">The auth token used has expired. Call <strong>b2_authorize_account</strong> again to get a new one.</td>
		</tr>
		<tr>
			<th>b2_copy_file</th>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_create_bucket</th>
		</tr>
		<tr>
			<th>b2_create_key</th>
		</tr>
		<tr>
			<th>b2_delete_bucket</th>
		</tr>
		<tr>
			<th>b2_delete_file_version</th>
		</tr>
		<tr>
			<th>b2_delete_key</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
		<tr>
			<th>b2_finish_large_file</th>
		</tr>
		<tr>
			<th>b2_get_download_authorization</th>
		</tr>
		<tr>
			<th>b2_get_file_info</th>
		</tr>
		<tr>
			<th>b2_get_upload_part_url</th>
		</tr>
		<tr>
			<th>b2_get_upload_url</th>
		</tr>
		<tr>
			<th>b2_hide_file</th>
		</tr>
		<tr>
			<th>b2_list_buckets</th>
		</tr>
		<tr>
			<th>b2_list_file_names</th>
		</tr>
		<tr>
			<th>b2_list_file_versions</th>
		</tr>
		<tr>
			<th>b2_list_keys</th>
		</tr>
		<tr>
			<th>b2_list_parts</th>
		</tr>
		<tr>
			<th>b2_list_unfinished_large_files</th>
		</tr>
		<tr>
			<th>b2_start_large_file</th>
		</tr>
		<tr>
			<th>b2_update_file_legal_hold</th>
		</tr>
		<tr>
			<th>b2_update_file_retention</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
			<td>The auth token used is not valid. Call <strong>b2_get_upload_url</strong> again to get a new one.</td>
		</tr>
		<tr>
			<th>b2_upload_part</th>
			<td>The auth token used is not valid. Call <strong>b2_get_upload_part_url</strong> again to get a new one.</td>
		</tr>
	</tbody>
</table>

### Code `access_denied`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_delete_file_version</th>
			<td>Access Denied. The delete was not allowed because File Lock is enabled on the file.</td>
		</tr>
	</tbody>
</table>



## **HTTP 403** (Forbidden)

### Code `cap_exceeded`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_copy_file</th>
			<td rowspan="2">Class C transaction usage cap exceeded.</td>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_update_file_legal_hold</th>
			<td rowspan="3">Class A transaction usage cap exceeded.</td>
		</tr>
		<tr>
			<th>b2_update_file_retention</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
		</tr>
	</tbody>
</table>

### Code `storage_cap_exceeded`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_get_upload_part_url</th>
			<td rowspan="2">Class C transaction usage cap exceeded.</td>
		</tr>
		<tr>
			<th>b2_get_upload_url</th>
		</tr>
	</tbody>
</table>

### Code `transaction_cap_exceeded`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_authorize_account</th>
			<td>Class C transaction usage cap exceeded.</td>
		</tr>
	</tbody>
</table>

### Code `access_denied`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_copy_file</th>
			<td rowspan="4">The provided customer-managed encryption key is wrong.</td>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
	</tbody>
</table>

### Code `download_cap_exceeded`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_download_file_by_id</th>
			<td rowspan="2">Class B transactions usage cap exceeded.</td>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
	</tbody>
</table>


## **HTTP 404** (Not Found)

### Code `not_found`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_copy_file</th>
			<td rowspan="6">File is not in B2 Cloud Storage.</td>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
		<tr>
			<th>b2_get_file_info</th>
		</tr>
		<tr>
			<th>b2_hide_file</th>
		</tr>
	</tbody>
</table>


## **HTTP 405** (Method Not Allowed)

### Code `method_not_allowed`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_copy_file</th>
			<td rowspan="4">Only **POST** is supported.</td>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
		</tr>
		<tr>
			<th>b2_upload_part</th>
		</tr>
		<tr>
			<th>b2_update_file_legal_hold</th>
			<td rowspan="2">This operation is not allowed because the specified file is a "hide marker."</td>
		</tr>
		<tr>
			<th>b2_update_file_retention</th>
		</tr>
	</tbody>
</table>

## **HTTP 408** (Request Timeout)

### Code `request_timeout`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_copy_file</th>
			<td rowspan="4">The service timed out reading the uploaded file.</td>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_upload_file</th>
		</tr>
		<tr>
			<th>b2_upload_part</th>
		</tr>
	</tbody>
</table>


## **HTTP 409** (Conflict)

### Code `conflict`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_update_bucket</th>
			<td>The <code>ifRevisionIs</code> test failed.</td>
		</tr>
	</tbody>
</table>


## **HTTP 416** (Range Not Satisfiable)

### Code `range_not_satisfiable`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_copy_file</th>
			<td rowspan="4">The <code>Range</code> header in the request is valid but cannot be satisfied for the file.</td>
		</tr>
		<tr>
			<th>b2_copy_part</th>
		</tr>
		<tr>
			<th>b2_download_file_by_id</th>
		</tr>
		<tr>
			<th>b2_download_file_by_name</th>
		</tr>
	</tbody>
</table>

## **HTTP 429** (Too Many Requests)

> B2 may limit API requests on a per-account basis.

## **HTTP 500** (Internal Server Error)

> An unexpected error has occurred.

## **HTTP 503** (Service Unavailable)

### Code `service_unavailable`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_get_download_authorization</th>
			<td rowspan="2">The service is temporarily unavailable. The message returned with the error will describe the problem.</td>
		</tr>
		<tr>
			<th>b2_get_upload_url</th>
		</tr>
		<tr>
			<th>b2_get_upload_part_url</th>
			<td>No uploads available in vault <code>vaultId</code>.</td>
		</tr>
		<tr>
			<th>b2_upload_file</th>
			<td>Call <code>b2_get_upload_url</code> again to get a new auth token.</td>
		</tr>
		<tr>
			<th>b2_upload_part</th>
			<td>Call <code>b2_get_upload_part_url</code> again to get a new auth token.</td>
		</tr>
	</tbody>
</table>

### Code `bad_request`:

<table>
	<thead>
		<tr>
			<th>API Operation</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th>b2_list_file_versions</th>
			<td rowspan="2">Timed out while iterating and skipping files.</td>
		</tr>
		<tr>
			<th>b2_list_file_names</th>
		</tr>
	</tbody>
</table>