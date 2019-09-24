crtsh()
{
curl -s https://crt.sh/?q=%.$1  | sed 's/<\/\?[^>]\+>//g' | grep $1
}

certspotter()
{
curl -s https://certspotter.com/api/v0/certs\?domain\=$1 | jq '.[].dns_names[]' | sed 's/\"//g' | sed 's/\*\.//g' | sort -u | grep $1
}

certnmap()
{
curl https://certspotter.com/api/v0/certs\?domain\=$1 | jq '.[].dns_names[]' | sed 's/\"//g' | sed 's/\*\.//g' | sort -u | grep $1  | nmap -T5 -Pn -s$
}

certbrute()
{
cat $1.txt | while read line; do python3 dirsearch.py -e . -u "https://$line"; done
}

ipinfo(){
curl http://ipinfo.io/$1
}

dirsearch(){
cd ~/tools/dirsearch*
python3 dirsearch.py -e . -u $1
}

sublist3r()
{
python3 ~/tools/Sublist3r/sublist3r.py -d $1 -t 10 -v -o
}

aquatone()
{
cat ~/tools/finalresults/livedomains.txt | aquatone -chrome-path /snap/bin/chromium -out ~/tools/finalresults/aqua_out -threads 5
}

knock(){
cd ~/tools/knock/knockpy
python3 knockpy.py -w list.txt $1
}

amass()
{
amass enum -src -brute -min-for-recursive 2 -d $1
}
